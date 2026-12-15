# vAi로 Qwen3.8 27B 구현: 모델 선정과 구현 계획

- 팀: Team A
  - A 담당(Gated DeltaNet 커스텀 노드·커널): 조정원
  - B 담당(원본 실행, 로더, 어텐션 층, 전처리·후처리, demo.cpp): 최성식
- 최종 마감: 2027년 1월 6일(수) 마지막 미팅
- 내부 목표: 2026년 12월 29일(화)까지 ①~⑤ 완료, 12/30~1/5는 예비 기간
- 휴무: 12/24(목), 12/25(금), 1/1(금), 주말
- 작업일: 12/7부터 12/29까지 15일
- 산출물 위치: `models/experimental/qwen38/`

---

## 1. 모델 후보 정보

### 1.1 모델명과 원본

| 항목 | 내용 |
|---|---|
| 모델 | Qwen3.8 27B (`Qwen/Qwen3.8-27B`) |
| 원본 링크 | https://huggingface.co/Qwen/Qwen3.8-27B |
| 원본 구현 | Hugging Face `transformers` 5.26.0 정식 버전의 `Qwen3_5ForConditionalGeneration` (`transformers/models/qwen3_5/modeling_qwen3_5.py`) |
| 가중치 형식 | BF16 `.safetensors` 18개, 저장소 전체 약 55.6GB. safetensors이므로 별도 변환 스크립트는 필요 없습니다 |
| 라이선스 | 가중치: Apache-2.0. 원본 코드(`transformers`): Apache-2.0 |
| 다운로드 | Hugging Face에서 로그인 없이 받을 수 있습니다 |

### 1.2 팀원 GPU와 실행 기준

| 팀원 | GPU | 메모리 |
|---|---|---|
| 조정원 | Radeon 8060S (Ryzen AI Max+ 395) | CPU/GPU 공유 128GB |
| 최성식 | Radeon 8060S (HP Z2 Mini G1a, Ryzen AI Max+ 395) | CPU/GPU 공유 128GB |

- **실행 기준은 Radeon 8060S(공유 메모리 128GB)입니다.** 두 팀원의 GPU가 같으므로, 이 GPU에 27B 가중치와 중간 텐서, 캐시가 모두 들어가는지를 기준으로 삼습니다(1.4절).

### 1.3 입력 조건

| 항목 | 값 |
|---|---|
| 배치 | 1 |
| 최대 문맥 길이 | 4,096 토큰(프롬프트 + 생성) |
| 텍스트 입력 | chat template 적용, `enable_thinking=False`, 시스템 프롬프트 고정 |
| 이미지 입력 | 1장, RGB, smart resize 결과를 448×448로 고정(`min_pixels = max_pixels = 448×448`). 패치 16 → 28×28 = 784패치, 2×2 병합 후 196 토큰 |
| 생성 | greedy(`do_sample=False`), 최대 256 토큰 |
| dtype | vAi: 가중치 FP16, residual stream FP32, DeltaNet 상태 FP32. 원본: BF16(전체 모델), FP32(층 단위 테스트) |

### 1.4 GPU 메모리 예산 (Radeon 8060S, 위 입력 조건 기준)

| 항목 | 계산 | 크기 |
|---|---|---|
| 가중치 | 약 27B × 2바이트(FP16) | 약 54GB |
| KV 캐시 (어텐션 16층) | 16층 × K·V × KV 헤드 4 × 256 × 2바이트 × 4,096 토큰 | 약 256MB |
| DeltaNet 상태 (48층) | 48층 × 48헤드 × 128 × 128 × 4바이트(FP32) | 약 151MB |
| DeltaNet conv 상태 | 48층 × 10,240채널 × 3 × 2바이트 | 약 3MB |
| 중간 텐서 (프롬프트 4,096 토큰) | FFN 중간값 4,096 × 17,408 × 2 × 2바이트 등 | 약 1GB 이하 |
| 비전 인코더 중간 텐서 | 784패치 × 1,152차원 기준 | 약 100MB 이하 |
| **합계** | | **약 56GB** |

- lm head는 데모에서 마지막 토큰에만 계산합니다. 프롬프트 전체의 logits(4,096 × 248,320 × 4바이트 ≈ 4GB)를 한 번에 만들지 않습니다. teacher forcing 비교는 512 토큰 이하 입력으로 합니다.
- 원본 모델(BF16, CPU 실행)도 약 55GB를 씁니다. 같은 기계에서 vAi와 원본을 동시에 실행하면 128GB에 거의 차므로, 정답 출력은 미리 디스크에 저장하고 두 실행을 나눠서 돌립니다.

---

## 2. 구현 범위

### 2.1 Qwen3-VL과의 구조 비교

vAi에는 이미 Qwen3-VL(`models/experimental/qwen3vl`)이 구현되어 있습니다. Qwen3.8 27B는 비전 인코더가 이 모델과 같고, 텍스트 디코더가 크게 다릅니다.

| 항목 | Qwen3-VL 8B (vAi 구현) | Qwen3.8 27B |
|---|---|---|
| 층 수 / hidden | 36 / 4096 | 64 / 5120 |
| 층 구성 | 모두 일반 어텐션 | Gated DeltaNet 48층 + 일반 어텐션 16층 (3:1 반복) |
| 어텐션 헤드 | head_dim 128, KV 헤드 8 | head_dim 256, Q 헤드 24 / KV 헤드 4 |
| 어텐션 출력 게이트 | 없음 | sigmoid 게이트 (`attn * sigmoid(gate)`). config의 `output_gate_type: swish`는 원본 코드에서 쓰이지 않음 |
| RoPE | interleaved MRoPE, 헤드 전체 회전 | interleaved MRoPE, 헤드 차원의 25%(64)만 회전 |
| DeltaNet 설정 | 없음 | key 헤드 16, value 헤드 48, 헤드 차원 128, conv 길이 4, 상태 FP32 |
| FFN | SwiGLU | SwiGLU (17408) |
| 어휘 | Qwen3 어휘 | 248,320 |
| 비전 인코더 | 27블록, 1152차원, FFN 4304, DeepStack 사용 | 같은 설정, DeepStack 사용 안 함 |
| MTP 층 | 없음 | 1개 (추측 디코딩용이므로 생략) |

### 2.2 재사용하는 노드와 그룹

| 구성 요소 | vAi에 있는 것 | 비고 |
|---|---|---|
| 토큰 임베딩, lm head | `TokenEmbedding`, `Linear` | 어휘 크기만 변경 |
| 모든 projection | `Linear` | DeltaNet의 in/out projection 포함 |
| FFN | `GatedFeedForward` 그룹 | |
| QK-Norm | `TransformerConfig.withQkNorm` | 일반 어텐션 16층 |
| 어텐션 본체 (GQA) | `Attention`, `CacheManager` | head_dim 256 경로가 이미 있음(Gemma 3) |
| 출력 게이트 곱 | `GatedMul` (`ActType::Sigmoid`) | `act(a) * b` 형태. 다만 입력 하나 `[..., 2H]`를 반으로 나눠 쓰므로, 게이트와 어텐션 출력을 이어 붙이거나 입력 두 개짜리 변형이 필요 |
| MRoPE 위치 계산 | qwen3vl `processing.h` | |
| 비전 인코더 | qwen3vl `groups/vision-encoder.h`, `nodes/interp-pos-embed.h` | DeepStack만 끔 |
| 이미지 전처리, 토크나이저 | `vai/utils/`의 `ImageProcessor`, 토크나이저 | |
| 샘플링 | `Argmax` | 비교는 greedy로 고정 |

### 2.3 기존 노드를 고치거나 조합하는 부분

| 항목 | 해야 할 일 | 난이도 |
|---|---|---|
| Partial RoPE | 지금 RoPE는 `Attention`·`CacheManager` 셰이더 안에 합쳐져 있고 회전 차원 옵션이 없음. `RopeConfig`에 `rotaryDim`을 추가하고 독립 `Rope` 노드로 앞쪽 64차원만 미리 회전시키는 방식을 권장 | 중 |
| 출력 게이트 분리 | q_proj 출력에 query와 gate가 헤드마다 섞여 있음. 로더에서 가중치 행 순서를 `[query \| gate]`로 바꾸고 `Slice`로 분리 | 하 |
| Causal conv | lfm2vl의 `nodes/short-conv.h`는 상태 관리 방식은 맞지만 LFM 전용 게이트(`C * conv(B * x)`)가 셰이더에 들어 있음. 이를 바탕으로 게이트 없이 conv 후 SiLU를 적용하는 노드를 `qwen38/nodes/`에 추가 | 중 |
| DeltaNet 출력 gated norm | `RmsNorm` + `GatedMul`로 `norm(o) * silu(z)` 조합. 원본은 게이트를 FP32로 계산함 | 하 |
| 디코더 그룹 | `TransformerBlock`은 모든 층이 같다고 가정함. DeltaNet 3층 + 어텐션 1층이 반복되는 하이브리드 그룹을 `qwen38/groups/`에 신규 작성. residual stream은 upstream Gemma 3 수정(#71)처럼 FP32로 고정 | 중 |

### 2.4 새로 구현하는 노드와 커널

새 커널은 cooperative matrix 같은 확장 기능 없이 실행되는 기본 버전부터 구현합니다.

| 항목 | 내용 | 원본 대응 함수 | 난이도 |
|---|---|---|---|
| Gated delta rule (토큰 생성용) | 층마다 `[48, 128, 128]` FP32 상태를 한 단계씩 갱신 | `torch_recurrent_gated_delta_rule` | 상 |
| Gated delta rule (프롬프트용, chunk) | chunk 단위 병렬 계산. 일정이 부족하면 토큰 생성용 커널을 프롬프트에 반복 적용 | `torch_chunk_gated_delta_rule` | 상 |
| DeltaNet 게이트 파라미터 | `beta = sigmoid(b)`, `g = -exp(A_log) * softplus(a + dt_bias)` | `Qwen3_5GatedDeltaNet.forward` | 하 |
| Q/K L2 정규화 | 헤드별 L2 norm | `use_qk_l2norm_in_kernel` | 하 |
| Key 헤드 반복 | key 헤드 16개를 value 헤드 48개에 맞춰 반복(커널 안 인덱싱) | | 하 |
| DeltaNet 상태 관리 | 상태 버퍼 할당, 시퀀스 시작 시 초기화 | | 중 |

### 2.5 파일 구성

upstream의 `models/experimental/qwen3vl`, `lfm2vl`과 같은 구조로 작성합니다. 새 `ModelConfig`는 upstream #72의 규칙(체크포인트별 constexpr 프리셋, 역할 이름의 타워)을 따릅니다.

| 파일 | 내용 | 담당 |
|---|---|---|
| `net.h` | 원본 forward 순서대로 노드와 그룹을 연결한 모델 그래프 | 최성식 (DeltaNet 블록은 조정원) |
| `config.h` 또는 `net.h` 안의 `ModelConfig` | 27B 프리셋과 축소 모델 프리셋 | 최성식 |
| `qwen-weights.h` | safetensors 이름 → 노드 슬롯 매핑, BF16 → FP16 변환 | 최성식 |
| `groups/decoder.h` | 하이브리드 디코더 그룹 | 최성식 |
| `groups/gated-deltanet.h` | `GatedDeltaNetBlock` 그룹 | 조정원 |
| `groups/vision-encoder.h` | qwen3vl 비전 인코더 재사용(DeepStack 끔) | 최성식 |
| `nodes/`, `shaders/` | causal conv, gated delta rule, 게이트 파라미터, L2 정규화 | 조정원 |
| `processing.h` | 토큰화와 chat template, 이미지 전처리, MRoPE 위치, 디토큰화 | 최성식 |
| `demo.cpp` | 모델 생성 → 가중치 로딩 → 전처리 → 추론 → 후처리 → 결과 출력 | 최성식 |
| `tools/` (Python) | 정답 출력 저장 스크립트, 축소 모델 생성, 비교 스크립트 | 최성식 (층 단위 덤프는 조정원도 사용) |

가중치가 이미 `.safetensors` 형식이므로 `<배포명>-weights-convertor.py`는 만들지 않습니다.

---

## 3. 결과 검증 방법

같은 가중치 파일과 같은 입력을 vAi와 원본 구현에 넣고, 아래 단계별로 비교합니다.

### 3.1 원본 실행 환경

- `transformers==5.26.0` 정식 버전을 venv에 설치합니다. 개발 버전은 필요 없습니다.
- `fla`와 `causal_conv1d` 패키지는 설치하지 않습니다. 이 패키지가 있으면 `torch_chunk_gated_delta_rule` 등의 torch 구현 대신 외부 커널이 실행되기 때문입니다. 실행 시 torch 구현 경로로 실행되는지 확인합니다.
- 27B 전체 모델은 BF16으로 CPU에서 실행해 정답 출력을 디스크에 저장합니다. FP32(약 108GB)는 메모리가 부족합니다.
- 층 하나 단위 테스트는 FP32로 실행해서 커널 자체의 오차를 따로 확인합니다.
- 개발 중 반복 검증에는 같은 구조의 2~4층짜리 랜덤 가중치 축소 모델을 씁니다. Qwen3.8에는 27B보다 작은 공식 dense 모델이 없습니다.

### 3.2 전처리 일치

- **텍스트**: 같은 `tokenizer.json`과 `chat_template.jinja`로 만든 토큰 ID 배열이 완전히 같아야 합니다.
- **이미지**: 리사이즈, 정규화 평균·표준편차, 패치 분할, 시간 축 패치 복제 결과인 `pixel_values`가 허용 오차 안에서 같아야 합니다. `image_grid_thw`도 같아야 합니다.
- **위치**: MRoPE 위치 배열 `[T, 3]`이 정수 단위로 완전히 같아야 합니다.

### 3.3 모델 출력 일치

- 층별 hidden state의 최대 절대 오차와 코사인 유사도를 기록해서, 처음 어긋나는 층을 찾을 수 있게 합니다.
- 최종 logits는 teacher forcing(정답 토큰을 넣고 위치마다 logits를 비교)으로 비교합니다.
- 허용 오차 초안: 코사인 0.999 이상, top-1 일치율 99% 이상. vAi는 FP16, 원본은 BF16이므로 12/9에 실제 오차를 보고 확정합니다.

### 3.4 후처리 일치

- greedy 디코딩으로 고정합니다. `generation_config.json`의 temperature, top_p, top_k, repetition penalty가 적용되지 않게 합니다.
- 종료 토큰 목록, 최대 생성 길이, 디토큰화 옵션(`skip_special_tokens`)을 같게 맞춥니다.
- 생성 토큰 ID가 처음 N개까지 같아야 합니다. 갈라지는 지점이 있으면 그 위치의 top-1과 top-2 logits 차이(동점에 가까운지)를 함께 기록합니다.

### 3.5 RMSNorm 가중치 주의점 (원본 코드에서 확인)

- 일반 `Qwen3_5RMSNorm`: 가중치를 0으로 초기화하고 `x * (1 + w)`로 계산합니다. 로더에서 1을 더해 저장합니다.
- DeltaNet 출력의 `Qwen3_5RMSNormGated`: 가중치를 1로 초기화하고 `w * x`로 계산합니다. **1을 더하지 않습니다.**

### 3.6 기록 항목

결과표에 아래 항목을 남깁니다.

| 항목 | 내용 |
|---|---|
| 입력 | 텍스트 프롬프트 목록, 이미지 파일과 해시, 토큰 수 |
| 실행 환경 | GPU, 드라이버, vAi 커밋, `transformers`·torch 버전, 가중치 커밋 해시 |
| dtype | vAi와 원본 각각의 가중치·연산·상태 dtype |
| 허용 오차 | 단계별 기준값 |
| 결과 | 층별 최대 오차·코사인, logits top-1 일치율, 생성 토큰 일치 길이, 실패 사례와 원인 |

---

## 4. 단계별 계획표

### 4.1 단계별 목표 완료 날짜

| 단계 | 목표 완료 | 완료 기준 | 담당 |
|---|---|---|---|
| ① 원본 모델 실행 및 비교용 정답 출력 저장 | **12/9(수)** | 27B 텍스트·이미지 입력의 토큰 ID, `pixel_values`, 위치, 층별 출력, logits, 생성 토큰 저장. 축소 모델과 비교 스크립트 완성 | 최성식 |
| ② 가중치 변환 및 로더 구현 | **12/11(금)** | 27B safetensors를 노드 슬롯에 모두 할당, 누락·미사용 가중치 0개 | 최성식 |
| ③ 모델 그래프 구현 (커스텀 노드·커널 포함) | **12/22(화)** | 12/11: DeltaNet 층·어텐션 층 각각 단일 층 일치 / 12/16: 텍스트 그래프 전체 / 12/21: 비전 연결 / 12/22: chunk 커널 | 조정원, 최성식 |
| ④ 전처리·후처리 및 demo.cpp 구현 | **12/23(수)** | 12/16: 텍스트 데모 / 12/22: 이미지 전처리 일치 / 12/23: 이미지 + 텍스트 demo.cpp 완성 | 최성식 |
| ⑤ 원본과 출력 비교 및 팀원 GPU 교차 실행 | **12/29(화)** | 12/18: 텍스트 27B 일치 / 12/23: 이미지 입력 일치 / 12/28: 교차 실행 / 12/29: 결과표 | 조정원, 최성식 |
| 예비 기간 | 12/30 ~ 1/5 | 남은 불일치 수정, 발표 자료 | 조정원, 최성식 |
| 최종 미팅 | **1/6(수)** | | |

### 4.2 조정원 (A 담당): Gated DeltaNet 층 (커스텀 노드·커널)

| 날짜 | 작업 | 단계 |
|---|---|---|
| 12/7(월) | 원본 `Qwen3_5GatedDeltaNet`과 torch 구현 분석, 수식 정리. 게이트 파라미터·L2 정규화 커널 | ③ |
| 12/8(화) | causal conv 노드(게이트 없는 conv + SiLU) | ③ |
| 12/9(수) | 최성식 님과 `GatedDeltaNetBlock` 인터페이스 확정(12/8에서 이동). gated delta rule 커널: 토큰 생성용(한 단계 갱신). 원본 덤프 전까지는 직접 만든 FP32 단일 층 PyTorch 코드와 비교 | ③ |
| 12/10(목) | DeltaNet 상태 버퍼 할당과 초기화, `GatedDeltaNetBlock` 그룹 조립 | ③ |
| 12/11(금) | 단일 층 검증(FP32 원본 대비) → **DeltaNet 층 일치** | ③ |
| 12/14(월) | 최성식 님의 하이브리드 디코더 그룹에 DeltaNet 블록 연결 | ③ |
| 12/15(화) | 축소 모델로 전체 층 비교, 오차 원인 수정 | ③ |
| 12/16(수) | 27B 전체 모델로 층별 비교 | ⑤ |
| 12/17(목) ~ 12/18(금) | 프롬프트용 chunk 커널 착수. 12/18에 최성식 님과 텍스트 경로 일치 확인 | ③ ⑤ |
| 12/21(월) | chunk 커널 완성, 토큰 생성용 커널과 출력 일치 확인 → **저녁에 chunk 커널 계속 여부 결정** | ③ |
| 12/22(화) | 긴 프롬프트(수천 토큰)로 상태 누적 오차 확인 | ⑤ |
| 12/23(수) | 버그 수정, 간단한 성능 측정 | ③ |
| 12/28(월) | 교차 실행: 27B를 조정원 8060S에서 실행해 최성식 기계의 결과와 비교, 텍스트 검증 세트와 긴 프롬프트 실행 | ⑤ |
| 12/29(화) | DeltaNet 관련 불일치 정리, 커널 구조와 상태 관리 방식 문서화 | ⑤ |

### 4.3 최성식 (B 담당): 원본 실행, 로더, 어텐션 층, 전처리·후처리, demo.cpp

| 날짜 | 작업 | 단계 |
|---|---|---|
| 12/7(월) | `transformers==5.26.0` venv 구성, 가중치 다운로드(약 55.6GB), 원본 모델 실행 확인(torch 구현 경로인지 확인) | ① |
| 12/8(화) | 정답 출력 저장 스크립트(토큰 ID, `pixel_values`, 위치, 층별 출력, logits, 생성 토큰) | ① |
| 12/9(수) | 축소 모델 생성, 비교 스크립트(오차, 코사인, top-1). 조정원 님과 `GatedDeltaNetBlock` 인터페이스, 덤프 형식·허용 오차 확정 → **① 완료** | ① |
| 12/10(목) | 가중치 로더(이름 매핑, RMSNorm `1 + w` 처리, q_proj 행 순서 변경, BF16 → FP16). upstream #72 규칙에 맞춘 `ModelConfig` | ② |
| 12/11(금) | 로더 완성(누락·미사용 가중치 확인) → **② 완료**. Partial RoPE(`rotaryDim`) 착수 | ② ③ |
| 12/14(월) | Partial RoPE, 출력 게이트 분리, 어텐션 단일 층 검증. 조정원 님과 DeltaNet 블록 연결 | ③ |
| 12/15(화) | 하이브리드 디코더 그룹(residual FP32), 토크나이저·chat template 적용, 토큰 ID 일치 확인 | ③ ④ |
| 12/16(수) | 텍스트 데모(greedy 생성, 종료 토큰과 디토큰화 옵션 맞춤) | ④ |
| 12/17(목) | FP16 오버플로 점검, teacher forcing 비교 준비 | ⑤ |
| 12/18(금) | teacher forcing logits 비교 → **텍스트 27B 일치** | ⑤ |
| 12/21(월) | qwen3vl 비전 인코더 연결(DeepStack 끔) | ③ |
| 12/22(화) | 이미지 전처리 비교(`pixel_values`, `image_grid_thw`, 위치) | ④ |
| 12/23(수) | demo.cpp 완성, 이미지 + 텍스트 입력의 logits와 생성 결과 비교 → **④ 완료** | ④ ⑤ |
| 12/28(월) | 교차 실행: 27B를 최성식 8060S에서 실행해 조정원 기계의 결과와 비교, 이미지 검증 세트 실행 | ⑤ |
| 12/29(화) | 전체 결과표 취합, 재현 문서(가중치 버전, 실행 명령, 전처리·후처리 조건, 허용 오차) → **⑤ 완료** | ⑤ |

조정원 님의 12/11 마일스톤과 최성식 님의 어텐션 단일 층 검증(12/14)이 맞춰지지 않으면, 12/14 연결 작업을 하루 늦추고 12/16 텍스트 그래프 목표를 유지합니다.

### 4.4 두 사람이 함께 맞추는 날

| 날짜 | 내용 |
|---|---|
| 12/9(수) | `GatedDeltaNetBlock` 인터페이스(`in0`/`out0` `[T, 5120]`, 상태 초기화 함수) 확정, 덤프 형식과 허용 오차 확정 (인터페이스 확정은 조정원 님 개인 사정으로 12/8에서 이동) |
| 12/14(월) | DeltaNet 블록을 디코더에 연결 |
| 12/18(금) | 텍스트 27B 일치 확인. 실패하면 12/21부터 두 사람 모두 텍스트 정확도에 집중하고 비전은 예비 기간으로 미룸 |
| 12/21(월) | chunk 커널 계속 여부 결정. 맞지 않으면 토큰 생성용 커널을 프롬프트에 반복 적용하는 방식으로 마감 |
| 12/28(월) | 교차 실행 |
| 12/29(화) | 결과표와 재현 문서 확정 |

### 4.5 교차 실행 계획 (⑤)

| 실행 | 모델 | GPU | 비교 대상 |
|---|---|---|---|
| 1 | 27B | 최성식 8060S | 원본 정답 출력 |
| 2 | 27B | 조정원 8060S | 원본 정답 출력, 실행 1 결과 |

두 기계는 GPU가 같지만 드라이버와 설정이 다를 수 있으므로, 같은 입력에서 vAi 출력이 서로 같은지도 확인합니다. 결과표에는 각 기계의 드라이버 버전과 GPU 할당 메모리를 함께 기록합니다.

---

## 5. 위험 요소

1. **1주차 지연**: 원본 실행 환경과 가중치 준비가 12/2 계획에서 12/7로 밀렸습니다. ① 완료(12/9)가 늦어지면 모든 검증이 밀리므로, 조정원 님은 원본 덤프 없이 진행할 수 있는 커널 작업을 먼저 합니다.
2. **DeltaNet 수치 오차**: 상태가 토큰마다 누적되므로 짧은 입력에서는 맞다가 긴 입력에서 어긋날 수 있습니다. 12/22에 긴 프롬프트 검증을 따로 둡니다.
3. **FP16 범위**: BF16 가중치나 중간값이 FP16 범위(65504)를 넘으면 출력이 깨집니다. upstream에서 Gemma 3가 같은 문제를 겪어 residual stream을 FP32로 고정했으므로(#71), 처음부터 같은 방식을 씁니다. 다른 지점에서 문제가 생기면 해당 노드만 FP32로 계산합니다.
4. **upstream 변경**: `ModelConfig` 규칙이 바뀌었습니다(#72, 하위 호환 깨짐). 작업 시작 전에 각자 vAi를 최신 master로 맞춥니다.
5. **공유 메모리**: 8060S는 CPU와 GPU가 128GB를 나눠 씁니다. 원본(약 55GB)과 vAi(약 56GB)를 동시에 실행하지 않습니다. 두 기계의 GPU 할당 가능 메모리(BIOS·커널 설정)를 12/7에 확인합니다.

---

## 참고

- [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)
- [Qwen/Qwen3.8-27B config.json](https://huggingface.co/Qwen/Qwen3.8-27B/blob/main/config.json)
- [transformers `modeling_qwen3_5.py`](https://github.com/huggingface/transformers/tree/main/src/transformers/models/qwen3_5)
- [Qwen3.8 27B 구조 설명 (Sebastian Raschka)](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-8-27b/)
- [vAi 저장소](https://github.com/vaistrata/vAi)

---

## 진행 기록

### 2026-12-06(일)

- 팀 포크 생성: https://github.com/mungsik/vAi (개인 계정 mungsik). 조정원 님(`jwjo7936`) collaborator 초대·수락 완료(12/6).
- 로컬 사본 remote 정리: 회사 Mac `13th-vulkan/vAi`와 워크스테이션 `~/mungsik/vAi` 모두 `origin=mungsik/vAi`, `upstream=vaistrata/vAi`(push 차단). 둘 다 upstream master `b82a389`(#72 포함)로 맞춤. 집 Mac에서는 `git clone --recursive git@github.com:mungsik/vAi.git` 후 `git remote add upstream https://github.com/vaistrata/vAi.git`로 같은 구성을 만듭니다.
- 원본 실행 환경 사전 확인: `transformers==5.26.0` 정식 버전에 `qwen3_5` 구현이 있음. 가중치는 Apache-2.0, safetensors 18개(약 55.6GB).
- 워크스테이션 상태: `transformers` 미설치, Qwen3.8-27B 가중치 미다운로드(HF 캐시에 `refs`만 있음).
- 다음 작업(12/7, 최성식): 워크스테이션 venv 구성, 가중치 다운로드, 원본 모델 실행 확인(①).
- 일정 변경: `GatedDeltaNetBlock` 인터페이스 확정을 12/8(화)에서 12/9(수)로 옮김(조정원 님 개인 사정). 12/9에 덤프 형식·허용 오차와 함께 확정합니다. 인터페이스가 실제로 필요한 블록 조립은 12/10이라 이후 일정은 그대로입니다.

### 2026-12-09(수): ① 완료

- 워크스테이션 `~/mungsik/qwen38-ref/`: 원본 실행 venv(`.venv`, CPU torch 2.15.0, transformers 5.26.0)와 GPU용 venv(`.venv-rocm`, torch 2.14.1+rocm7.2). 시스템에 `python3.14-venv`가 없어서 `python3 -m venv --without-pip` 후 `pip3 --python <venv>`로 설치.
- 가중치 다운로드 완료(HF 캐시, 52GB).
- 정답 출력: `dumps-27b/`(BF16, CPU, 입력 3개 `text_ko`, `text_en`, `image_dog`, 생성 최대 64토큰). 생성 결과 정상. 축소 모델 정답 출력은 `dumps-tiny/`(FP32).
- 스크립트(포크 `feat/qwen38-reference`, `models/experimental/qwen38/tools/`): `dump_reference.py`, `make_tiny_model.py`, `compare.py`.
- **주의 1**: GPU에서 transformers가 Hub의 외부 커널(`Atlas-Inference/gdn` 등)을 자동으로 받아 DeltaNet을 대신 실행함. `USE_HUB_KERNELS=NO`로 꺼야 원본 torch 구현이 정답이 됨(스크립트가 강제 설정).
- **주의 2**: 원본끼리도 CPU와 GPU(BF16) 결과가 다름. 텍스트는 마지막 층 코사인 약 0.9998, logits top-1 98~100%. 이미지는 마지막 층 코사인 0.970, top-1 88.6%. 허용 오차 초안(코사인 0.999, top-1 99%)은 원본끼리도 통과하지 못하므로 다시 정해야 함(미결정).
- GPU로 원본을 돌려도 빠르지 않음(전체 2분 24초, CPU 1분 50초). 정답 출력은 CPU 결과를 기준으로 씀.

### 2026-12-13(일): ② 가중치 로더

- `models/experimental/qwen38/config.h`: `ModelConfig::_27B()`, `ModelConfig::Tiny()`(upstream #72 규칙).
- `models/experimental/qwen38/qwen-weights.h`: 체크포인트 → `Weights` 묶음(이름 매핑과 변환). 노드 슬롯에 넣는 `loadWeights(net)`는 `net.h`가 생기면 대입만 추가하면 됨. **`DeltaNetBlockWeights`가 조정원 님 `GatedDeltaNetBlock`이 받을 가중치 목록(인터페이스)임.**
- 변환: Qwen3_5RMSNorm은 `1 + w`, DeltaNet gated norm은 `w` 그대로, q_proj는 `[모든 query | 모든 gate]`로 행 재배치, conv1d `[C, L]`, `-exp(A_log)` FP32, gate·up 이어 붙임, patch conv 시간 축 합산. `mtp.*` 15개는 읽지 않음.
- 검증: 27B에서 MTP 외 1184개를 모두 읽음(남은 것 0개), PyTorch로 따로 계산한 1136개 텐서 값과 일치. FP16 범위를 넘는 가중치 0개. 2^-14 미만이라 0이 되는 값은 전체의 0.4%(vAi 변환 방식).
- 계획서 수정: 어텐션 출력 게이트는 swish가 아니라 **sigmoid**(원본 코드 기준).
- 다음(12/14): Partial RoPE, 출력 게이트, 어텐션 단일 층 검증. 조정원 님 진행 상황과 허용 오차 확정 필요.

### 2026-12-15(화): 어텐션 단일 층 일치 (12/14 계획분)

- upstream 최신(#83, `23f068c`)을 포크 `master`에 반영하고 `feat/qwen38-reference`에 merge(`8033762`). 로더 결과는 merge 전과 같음(tiny 통계 동일).
- **Partial RoPE**(`6a88a10`, vAi 공통 코드 수정): `RopeConfig::rotaryDim`(0이면 헤드 전체), `rope.comp`는 앞쪽 `rotaryDim`만 회전하고 나머지는 그대로 복사, `Rope` 노드에 token-major 입력(`tokenMajor`) 추가. `Attention`·`CacheManager` 안의 RoPE는 partial을 지원하지 않으므로(검사만 추가) 앞에서 `Rope` 노드로 회전. `test-rope-qwen38`: transformers 수식 대비 회전 차원 최대 오차 9e-4(위치 최대 4096, fp32 각도 한계), 나머지 차원 오차 0.
- **어텐션 그룹**(`727f6df`, `qwen38/groups/attention.h`의 `GatedAttention`): q_proj → `Slice`로 query·gate 분리 → QK norm → partial `Rope` → `CacheManager`(RoPE 없음) → `Attention` → `* sigmoid(gate)` → o_proj.
- **검증**(`tools/dump_attention.py`, `test-attention-qwen38`): tiny의 어텐션 층(layer 3)에 고정 입력과 `image_dog`의 실제 MRoPE 위치(233토큰)를 넣어 원본 출력과 비교. prefill과 KV 캐시 decode(225 + 8토큰) 모두 확인.

  | 설정 | prefill 코사인 | decode 코사인 |
  |---|---|---|
  | fp16, Linear fp32 누적 | 0.9999997 | 0.9999996 |
  | fp16, Linear fp16 누적(vAi 기본값) | 0.9999791 | 0.9999899 |

- **주의 3**: upstream #83부터 Linear 기본 누적이 fp16. 커밋 설명과 달리 AMD 경로에서는 fp32 입력·가중치도 fp16으로 누적함(fp32 예외는 Intel 경로에만 있음). 정확도가 필요하면 net의 `tuneDtypes<Name>()`에서 `tune(linear.accDtype(), Dtype::Fp32)`로 지정. 27B 비교 때 fp16 누적 오차가 64층에 걸쳐 얼마나 쌓이는지 확인 필요. AMD 행렬 코어는 fp32 입력도 fp16으로 바꿔 곱하므로, fp32로 돌려도 fp16 반올림 수준(약 1e-3) 오차는 남음.
- 테스트 실행이 멈춘 일이 두 번 있었으나 재현되지 않음(30회 반복 모두 정상). 다시 생기면 기록.
- 다음: 하이브리드 디코더 그룹(DeltaNet 자리는 정원 님 블록 연결 전까지 비워 두거나 임시 처리), 토크나이저·chat template 토큰 ID 일치. 정원 님 진행 상황 확인 필요.
- **토크나이저·chat template**(`1811e96`): vAi 토크나이저가 Qwen3.8의 `tokenizer.json`을 읽지 못했음. 분할 정규식이 결합 문자를 글자와 묶는 `[\p{L}\p{M}]+`를 쓰는데 `\p{M}`이 미지원 → `vai/utils/tokenizer.cpp`에 `\p{M}` 추가(Python `unicodedata` 16.0에서 생성한 321개 범위). `qwen38/processing.h`: `chatPrompt()`(`enable_thinking=False`라 답변 앞에 빈 `<think>\n\n</think>\n\n`), 이미지 자리 확장, 종료 토큰.
- 검증(`tools/make_tokenizer_cases.py`, `test-tokenizer-qwen38`): 27B 정답 출력 3개(chat 문자열, 프롬프트 토큰 ID, 생성 토큰 디코딩)와 어려운 문자열 14개(한국어, 한중일, 코드, 공백, 이모지, NFD 악센트, 특수 토큰 등) → **17개 모두 일치**.
- **계획서 수정**: 종료 토큰은 `<|im_end|>`(248046)와 `<|endoftext|>`(248044) 두 개(27B `generation_config.json`). 기존에 적은 "248044 = `<|im_end|>`"는 틀림. tiny는 설정 파일이 달라 248044 하나만 씀.
- **하이브리드 디코더 뼈대**(`16dd7df`, `qwen38/groups/decoder.h`): `AttentionBlock`(norm1 → `GatedAttention` → norm2 → gated FFN, residual 두 번은 각 가지의 마지막 projection에 합침), `DeltaNetStub`(정원 님 블록 자리. `out0 = in0`, 인터페이스 `in0`/`out0` `[T, D]`·`resetState()`만 맞춰 둠), `Decoder<DeltaNetBlock>`(체크포인트 순서대로 DeltaNet 3 : 어텐션 1 + final norm). 27B·tiny 디코더 전체가 빌드됨.
- 검증(`tools/make_block_case.py`, `test-block-qwen38`): tiny의 마지막 블록(어텐션)에 실제 활성값 `hidden_states[3]`을 넣어 `hidden_states[4]`(블록 출력의 final norm)와 비교. 정답은 원본 모듈로 다시 계산해 차이 0 확인. residual stream은 fp32.

  | 케이스 | fp16, Linear fp32 누적 | fp16, Linear fp16 누적(기본값) |
  |---|---|---|
  | text_en (41토큰) | 0.9999999 | 0.9999919 |
  | text_ko (41토큰) | 0.9999999 | 0.9999919 |
  | image_dog (233토큰) | 1.0000000 | 0.9999977 |

  (prefill 코사인. KV 캐시 decode 8토큰도 모두 같은 수준으로 통과)
- 남은 것: 텍스트 데모(임베딩·lm head·생성 루프, 12/16). DeltaNet 없이는 원본과 같은 출력이 나오지 않으므로 틀과 실행 경로만 확인 가능.

### 2026-12-16(수): 텍스트 데모 틀

- `qwen38/net.h`, `demo.cpp`(`23f3074`): 임베딩 → 하이브리드 디코더(마지막 블록은 마지막 행만) → lm head → `Argmax`(greedy). `prefill()`은 텍스트를 세 MRoPE 축 모두 같은 위치로, `decode()`는 한 토큰씩, `resetCache()`는 KV 캐시와 DeltaNet 상태 초기화. dtype 설정 `"base"`(residual·logits fp32), `"acc32"`(어텐션 블록 Linear·lm head도 fp32 누적). 이미지 입력은 아직 없음(12/21 비전 연결).
- 실행: `demo-qwen38 <ckpt dir> [27B|tiny] [prompt] [max new tokens] [acc32]`. 토큰화 → prefill → 종료 토큰(`<|im_end|>`, `<|endoftext|>`)이나 길이 제한까지 decode → 디토큰화.
- 검증(`tools/stub_reference.py`): 원본 모델의 DeltaNet 층도 "입력 그대로 통과"로 바꿔 greedy 생성 → vAi 데모와 비교. 임베딩·위치·lm head·greedy·decode 루프 전체 확인용.
  - tiny, 영어 프롬프트 16토큰: **16개 모두 일치**
  - tiny, 한국어 프롬프트 64토큰: 49번째까지 일치(acc32는 47번째). 갈라진 위치에서 원본 1·2위 logit 차이가 0.003, 0.0008인 거의 동점이라 fp16 오차로 순위가 바뀐 것. tiny는 무작위 가중치라 logit이 평평해서 동점이 잦음 → 생성 토큰 비교보다 teacher forcing logits 비교가 정확함.
- 정원 님 블록이 들어오면 `net.h`의 `using DeltaNetBlock = DeltaNetStub;`만 바꾸고 `load()`에 DeltaNet 가중치 대입을 추가하면 됨.
