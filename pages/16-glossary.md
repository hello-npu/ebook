## 개요

이 책에서 쓰는 용어의 표기와 뜻을 모았습니다. 본문은 이 표기를 따르고, 처음 등장할 때 `한글(English)` 형태로 영문을 병기합니다. 영문 약어(NPU, GPU, vLLM 등)는 그대로 씁니다. 각 용어가 처음 나오는 장을 함께 적었습니다. 새 용어가 생기면 해당 분류의 표에 추가합니다.

## 1. 하드웨어

| 용어 | 영문 | 설명 | 처음 나오는 장 |
|---|---|---|---|
| NPU | Neural Processing Unit | 신경망 추론에 필요한 행렬 연산과 데이터 이동에 맞춰 설계한 전용 프로세서 | [1장](https://wikidocs.net/504042) |
| GPU | Graphics Processing Unit | 수많은 코어로 병렬 연산을 하는 범용 가속기. 그래픽용으로 출발해 AI 학습·추론에 널리 쓰임 | [1장](https://wikidocs.net/504042) |
| 리벨리온 | Rebellions | NPU를 만드는 국내 회사. 이 책의 실습 장비인 ATOM 계열 NPU를 만듦 | [1장](https://wikidocs.net/504042) |
| ATOM | ATOM | 리벨리온의 추론용 NPU 제품군. 이 책의 실습 장비(RBLN-CA22)가 여기에 속함 | [1장](https://wikidocs.net/504042) |
| 시스톨릭 어레이 | systolic array | 연산기를 격자로 배열하고 데이터를 이웃 연산기로 흘려보내며 행렬곱을 계산하는 구조 | [2장](https://wikidocs.net/504043) |
| 텐서 코어 | Tensor Core | NVIDIA GPU 안의 행렬곱 전용 연산 장치 | [1장](https://wikidocs.net/504042) |
| SM | Streaming Multiprocessor | NVIDIA GPU의 연산 단위. 여러 코어와 공유 메모리를 묶은 블록 | [1장](https://wikidocs.net/504042) |
| 워프 | warp | NVIDIA GPU에서 한 명령을 함께 실행하는 32개 스레드 묶음 | [1장](https://wikidocs.net/504042) |
| MAC | multiply-accumulate | 곱한 값을 누적합에 더하는 연산. 행렬곱의 기본 단위이자 연산기 성능의 척도 | [1장](https://wikidocs.net/504042) |
| 스크래치패드 메모리 | scratch pad memory | 프로그램(컴파일러)이 직접 관리하는 칩 내부 버퍼. 캐시와 달리 무엇을 둘지 미리 정함 | [1장](https://wikidocs.net/504042) |
| DMA | Direct Memory Access | 연산기를 거치지 않고 메모리 사이에서 데이터를 옮기는 장치 | [1장](https://wikidocs.net/504042) |
| HBM | High Bandwidth Memory | 칩 가까이 쌓아 올려 대역폭을 크게 높인 외부 메모리 | [1장](https://wikidocs.net/504042) |
| 칩 외부 메모리 | off-chip memory | 연산 칩 바깥의 DRAM·HBM 등. 용량은 크지만 접근이 느리고 에너지가 많이 듦 | [1장](https://wikidocs.net/504042) |
| 대역폭 | bandwidth | 단위 시간에 옮길 수 있는 데이터 양 | [1장](https://wikidocs.net/504042) |
| 메모리 월 | memory wall | 연산 속도에 비해 메모리 대역폭이 느리게 늘어 메모리가 병목이 되는 현상 | [1장](https://wikidocs.net/504042) |
| 데이터 재사용 | data reuse | 한 번 가져온 데이터로 최대한 많은 연산을 하여 외부 메모리 접근을 줄이는 원칙 | [2장](https://wikidocs.net/504043) |
| 타일링 | tiling | 큰 행렬을 칩 내부 버퍼에 들어가는 작은 조각(타일)으로 나누어 처리하는 기법 | [2장](https://wikidocs.net/504043) |
| 이중 버퍼링 | double buffering | 두 버퍼를 번갈아 써서 한쪽을 연산하는 동안 다른 쪽에 다음 데이터를 싣는 기법 | [2장](https://wikidocs.net/504043) |

## 2. 소프트웨어와 컴파일

| 용어 | 영문 | 설명 | 처음 나오는 장 |
|---|---|---|---|
| RBLN SDK | RBLN SDK | 리벨리온 NPU용 개발 도구 모음. 컴파일러, 런타임, 드라이버, 모델 라이브러리를 포함함 | [1장](https://wikidocs.net/504042) |
| 컴파일 | compile | 모델을 특정 하드웨어에서 실행할 수 있는 형태로 변환하는 과정 | [1장](https://wikidocs.net/504042) |
| 사전 컴파일 | Ahead-of-Time, AOT | 실행 전에 입력 형상을 정해 그래프 전체를 미리 컴파일하는 방식. NPU의 기본 방식 | [1장](https://wikidocs.net/504042) |
| 즉시 실행 | eager execution | 연산을 만날 때마다 바로 실행하는 방식. PyTorch의 기본 방식 | [6장](https://wikidocs.net/504060) |
| 중간 표현 | Intermediate Representation, IR | 컴파일러가 모델을 분석·변환하려고 쓰는 내부 표현 | [6장](https://wikidocs.net/504060) |
| 연산자 | operator | 행렬곱, 합성곱, softmax처럼 그래프를 이루는 연산 하나하나 | [1장](https://wikidocs.net/504042) |
| 연산 융합 | operator fusion | 여러 연산을 하나로 합쳐 중간 결과를 메모리에 쓰고 읽는 비용을 없애는 최적화 | [3장](https://wikidocs.net/504044) |
| 폴백 | fallback | NPU가 지원하지 않는 연산을 CPU 등 다른 장치가 대신 처리하는 것 | [1장](https://wikidocs.net/504042) |
| 텐서 형상 | shape | 텐서의 차원별 크기. 정적 그래프에서는 컴파일 때 고정됨 | [6장](https://wikidocs.net/504060) |
| 버킷팅 | bucketing | 입력 길이 몇 가지에 맞춰 그래프를 미리 여러 개 컴파일해 두는 방법 | [6장](https://wikidocs.net/504060) |
| UMD / KMD | User Mode Driver / Kernel Mode Driver | 사용자 공간에서 명령을 만드는 드라이버와 운영체제 커널에서 장치를 직접 다루는 드라이버 | [5장](https://wikidocs.net/504046) |
| 명령 버퍼 | command buffer | 장치가 실행할 명령을 모아 둔 메모리. 명령 큐(command queue)에 넣어 실행함 | [6장](https://wikidocs.net/504060) |
| 실행 추적 | trace | 실행 중 연산별 시작·끝 시각을 기록한 것. 프로파일러로 병목을 찾을 때 씀 | [6장](https://wikidocs.net/504060) |

## 3. 정밀도와 양자화

| 용어 | 영문 | 설명 | 처음 나오는 장 |
|---|---|---|---|
| 양자화 | quantization | 가중치·활성값을 낮은 정밀도로 표현해 연산·메모리를 줄이는 기법 | [1장](https://wikidocs.net/504042) |
| 가중치 | weight | 학습으로 정해진 모델의 매개변수 | [4장](https://wikidocs.net/504045) |
| 활성값 | activation | 입력이 각 층을 지나며 만들어지는 중간 값. 입력마다 분포가 바뀜 | [1장](https://wikidocs.net/504042) |
| FP16 / BF16 | half precision / bfloat16 | 16비트 부동소수점 형식. BF16은 FP32와 같은 지수 범위를 갖고 가수를 줄인 형식 | [1장](https://wikidocs.net/504042) |
| 대칭 / 비대칭 양자화 | symmetric / asymmetric | 0을 기준으로 범위를 양쪽 대칭으로 두는 방식과 영점(zero point)을 따로 두는 방식 | [4장](https://wikidocs.net/504045) |
| 양자화 단위 | per-tensor / per-channel / per-group | 스케일 하나를 텐서 전체, 채널마다, 일정 개수 묶음마다 두는 방식. 뒤로 갈수록 정확하지만 비용이 큼 | [4장](https://wikidocs.net/504045) |
| 보정 | calibration | 대표 입력을 넣어 활성값 범위를 재고 양자화 스케일을 정하는 과정 | [4장](https://wikidocs.net/504045) |
| 이상값 | outlier | 분포에서 크게 벗어난 소수의 값. 양자화 오차의 주된 원인 | [4장](https://wikidocs.net/504045) |
| 가짜 양자화 | fake quantization | 학습 중 양자화·복원을 흉내 내 오차를 미리 반영하는 기법(QAT에서 사용) | [4장](https://wikidocs.net/504045) |
| 역양자화 | dequantization | 양자화된 값을 원래 정밀도로 되돌리는 것. 본문에서는 '복원'이라고도 씀 | [4장](https://wikidocs.net/504045) |
| 희소성 | sparsity | 값이 0인 원소가 많은 성질. 하드웨어가 지원하면 연산을 건너뛸 수 있음 | [1장](https://wikidocs.net/504042) |

## 4. LLM 추론

| 용어 | 영문 | 설명 | 처음 나오는 장 |
|---|---|---|---|
| 추론 | inference | 학습된 모델로 입력에 대한 결과를 내는 과정 | [1장](https://wikidocs.net/504042) |
| 학습 | training | 데이터로 모델의 가중치를 정하는 과정 | [1장](https://wikidocs.net/504042) |
| LLM | Large Language Model | 대규모 언어 모델. 다음 토큰을 예측하며 문장을 생성함 | [1장](https://wikidocs.net/504042) |
| 자기회귀 | autoregressive | 앞서 생성한 토큰을 다시 입력으로 넣어 다음 토큰을 하나씩 생성하는 방식 | [3장](https://wikidocs.net/504044) |
| 프리필 | prefill | 입력 프롬프트 전체를 한 번에 처리해 KV 캐시를 만드는 단계. 연산이 병목 | [1장](https://wikidocs.net/504042) |
| 디코드 | decode | 토큰을 하나씩 생성하는 단계. 가중치·KV 캐시를 읽는 메모리 대역폭이 병목 | [1장](https://wikidocs.net/504042) |
| KV 캐시 | KV cache | 이전 토큰의 키·값을 저장해 다음 토큰 계산 때 다시 쓰는 메모리 | [1장](https://wikidocs.net/504042) |
| 키 / 값 | key / value | 어텐션에서 질의(query)와 비교하는 기준(키)과 실제로 가져오는 내용(값) | [7장](https://wikidocs.net/504061) |
| GEMM | General Matrix-Matrix Multiplication | 행렬과 행렬의 곱. 프리필과 대부분의 선형층 연산 | [1장](https://wikidocs.net/504042) |
| GEMV | General Matrix-Vector Multiplication | 행렬과 벡터의 곱. 배치 1 디코드의 주 연산 | [7장](https://wikidocs.net/504061) |
| 연산 제한 / 메모리 제한 | compute-bound / memory-bound | 속도가 연산량에 묶인 상태와 메모리 대역폭에 묶인 상태 | [3장](https://wikidocs.net/504044) |
| 임베딩 | embedding | 입력을 의미를 담은 고정 길이 벡터로 바꾼 것 | [8장](https://wikidocs.net/504062) |

## 5. 서빙

| 용어 | 영문 | 설명 | 처음 나오는 장 |
|---|---|---|---|
| vLLM | vLLM | PagedAttention과 연속 배칭으로 처리량을 높인 오픈소스 LLM 추론·서빙 엔진 | [1장](https://wikidocs.net/504042) |
| vllm-rbln | vllm-rbln | vLLM을 리벨리온 NPU에서 돌리기 위한 백엔드 플러그인 | [5장](https://wikidocs.net/504046) |
| 정적 배칭 | static batching | 요청을 묶어 한꺼번에 시작하고 묶음 전체가 끝나야 다음 묶음을 받는 방식 | [10장](https://wikidocs.net/504064) |
| 연속 배칭 | continuous batching | 생성 스텝마다 끝난 요청을 빼고 새 요청을 넣는 방식 | [7장](https://wikidocs.net/504061) |
| 스텝 | iteration | 모든 요청이 토큰 하나씩 생성하는 한 번의 모델 실행 | [10장](https://wikidocs.net/504064) |
| HOL 블로킹 | Head-of-Line blocking | 앞선 긴 작업 때문에 뒤의 요청이 모두 기다리는 현상 | [10장](https://wikidocs.net/504064) |
| 텐서 병렬화 | Tensor Parallelism, TP | 한 층의 행렬을 여러 장치에 나누어 동시에 계산하는 방식 | [10장](https://wikidocs.net/504064) |
| 복제본 | replica | 같은 모델을 독립적으로 띄운 엔진 하나. 여러 개를 띄워 처리량을 늘림 | [10장](https://wikidocs.net/504064) |

## 6. 측정 지표

| 용어 | 영문 | 설명 | 처음 나오는 장 |
|---|---|---|---|
| 지연 시간 | latency | 요청 하나를 처리하는 데 걸리는 시간 | [1장](https://wikidocs.net/504042) |
| 처리량 | throughput | 단위 시간에 처리한 요청·토큰 수. 토큰 기준이면 tok/s(TPS)로 적음 | [1장](https://wikidocs.net/504042) |
| TTFT | Time To First Token | 요청부터 첫 토큰이 나오기까지의 시간. 주로 프리필이 결정함 | [1장](https://wikidocs.net/504042) |
| TPOT | Time Per Output Token | 첫 토큰 이후 토큰 사이의 평균 시간. 주로 디코드가 결정함 | [1장](https://wikidocs.net/504042) |
| 토큰당 에너지 | energy per token, J/token | 토큰 하나를 생성하는 데 든 에너지. 전력 효율(tokens/J)의 역수 | [1장](https://wikidocs.net/504042) |
| 교체 실험 | ablation | 구성 요소를 하나씩 빼거나 바꿔 그 효과를 확인하는 실험 | [8장](https://wikidocs.net/504062) |
