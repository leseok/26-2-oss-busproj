# 6002번 광역버스 만석 위험 안내

**동탄 예솔초 정류장에 다음으로 도착할 6002번 강남행 버스의 만석 위험을 안내하는 웹 서비스**입니다. 숭실대학교 2026학년도 2학기 오픈소스기초설계 02분반 10팀이 개발했습니다.

지금 잔여 좌석이 있어도 앞 정류장에서 승객이 타면 예솔초에 도착하기 전에 만석이 될 수 있습니다. 현재 위치·좌석과 과거 운행 기록을 함께 이용해 이용자가 버스를 더 기다릴지 판단하도록 돕습니다.

- **대상**은 6002번 강남행과 예솔초.호반2차.대원2차 정류장(ID `233002421`, 순번 13)입니다.
- **지원 범위**는 평일 오전 7시 이상 9시 미만(KST)입니다. 회귀 모델은 학습 자료가 있는 요일·시간대·접근 위치에서 판정합니다.
- **예측 목표**는 예솔초 도착 시 잔여 좌석이 0석인지입니다. 실제 API 평가에서는 유효한 도착 좌석을 관측한 운행만 채점합니다. 과거 자료의 학습·평가에는 예솔초 정차 중 첫 유효 카드 태그를 관측 정답으로 사용했습니다. [서비스 설계 기준](docs/service-design.md)

[설치 및 실행](#설치-및-실행) · [데이터와 모델 개선](#데이터와-모델-개선) · [검증 결과](#검증-결과)

## 서비스 화면과 주요 기능

![최종 웹 화면. 시뮬레이션 41번째 기록의 직접 관측 3석, 도착 시 만석 위험 점수, 예솔초까지 남은 정차 지점을 표시](docs/images/replay-desktop.png)

<details>
<summary>모바일 실행 화면</summary>

<img src="docs/images/replay-mobile.png" width="390" alt="모바일 화면에서 현재 3석과 도착 시 만석 위험 카드를 위아래로 표시">

</details>

B7의 최종 웹 화면입니다. 시뮬레이션 41번째 기록은 2026년 12월 3일 07:40에 창의고에서 한신더휴로 이동하던 차량의 **직접 관측 3석**을 보여 줍니다. 예솔초까지 정차 지점이 세 곳 남아 있었고 모델 위험 점수는 50.47%였습니다. 같은 차량은 3분 뒤 한신더휴에서 0석으로 관측됐습니다. 예솔초 도착 좌석은 관측되지 않았습니다. [B7 화면 검증](docs/b7-final-integration.md)

| 기능 | 화면에서 확인할 수 있는 내용 |
| --- | --- |
| 실시간 모드 | 백엔드가 위치 API를 약 60초마다 조회합니다. 브라우저는 `latest.json`을 5초마다 읽어 마지막 수신 시각과 차량 정보를 갱신합니다. 직전 위치로 안내를 유지할 때는 최근 조회 실패를 표시합니다. |
| 시뮬레이션 모드 | 12월 3~4일에 실제 수집한 API 기록을 최종 모델로 재생한 384개 결과를 탐색할 수 있습니다. API 키 없이 실행합니다. 재생 파일을 불러오지 못하면 가상 샘플을 별도로 표시합니다. |
| 현재 차량과 좌석 | 예솔초에 다음으로 접근하는 차량, 남은 정차 지점과 판정에 사용한 좌석을 표시합니다. 정차·이동 중 API 직접 관측과 같은 운행의 최근 확인 좌석을 구분합니다. |
| 도착 위험과 판단 보류 | 회귀 결과를 별도 카드로 표시합니다. 차량·좌석·위치가 불확실하거나 학습 범위를 벗어나면 보류 사유를 표시합니다. 0석이면 현재 만석을 알리고, 도착 시 위험 예측을 보류합니다. |
| 상세 분석 | 현재 좌석 기준선, 과거 시간대별 만석률 기준선, 로지스틱 회귀의 판정·보류를 비교할 수 있습니다. |

## 시스템 아키텍처

```mermaid
flowchart TD
    GBIS["경기도 GBIS<br/>위치·경유정류소 API"]
    History["과거 정류장별 운행기록·카드 태그"]
    ZIP["실제 수집한 GBIS 응답 ZIP<br/>2026-12-03 · 2026-12-04"]

    subgraph Live["Docker predictor · 실시간 모드"]
        Collect["API 조회와 원본 기록<br/>collect.py · probe_api.py · run_live.py"]
        Track["다음 차량 추적·좌석 보완·특징 생성<br/>live_bus_features.py"]
        Predict["세 방법의 판정·보류<br/>predict.py"]
        Publish["완성된 JSON을 교체 저장<br/>run_live.py"]
        Collect --> Track --> Predict --> Publish
    end

    History --> Prepare["pandas 운행 연결·시점 기준 좌석 복원<br/>prepare_bus_history.py · history_recovery 계열"]
    Prepare --> Export["A12 v2 학습 CSV<br/>export_a12_handoff.py"]
    Export --> Train["scikit-learn 4조건 학습·평가<br/>train_a12_conditions.py"]
    Train --> Model["최종 모델 파일<br/>a12_conditions.joblib · c2_new_observed"]
    GBIS --> Collect
    Model --> Predict
    ZIP --> Replay["같은 추적·판정 코드로 오프라인 재생<br/>replay_seat_model.py"]
    Model --> Replay

    subgraph Public["공개 폴더 · BUS_WEB_DIR"]
        Latest["latest.json"]
        Recording["replay_c2_new_observed.jsonl"]
        Assets["index.html · app.js · style.css"]
    end

    Publish --> Latest
    Replay --> Recording
    Latest --> Apache["Docker web · Apache httpd:2.4<br/>공개 폴더를 읽기 전용으로 제공"]
    Recording --> Apache
    Assets --> Apache
    Apache --> Browser["브라우저 · 실시간 / 시뮬레이션"]
```

`compose.yaml`은 Apache의 `web`과 Python의 `predictor`를 분리합니다. 기본 시뮬레이션은 `web`만 실행합니다. `live` 프로필에서는 `predictor`가 공유 폴더에 `latest.json`을 쓰며, Apache는 같은 폴더를 읽기 전용으로 제공하므로 브라우저가 GBIS에 직접 요청하지 않습니다. [Compose 설정](compose.yaml) · [predictor 이미지 설정](Dockerfile)

## 활용 오픈소스와 팀 구현

| 오픈소스 | 선택 이유와 활용 기능 | 팀이 구현한 부분 |
| --- | --- | --- |
| [pandas 2.3.3][pandas] · [BSD-3-Clause][pandas-license] | 표 형태의 카드 태그와 일별 기록을 시각으로 결합하고 집계하기 위해 `DataFrame`, `merge_asof`, `groupby`를 사용했습니다. | 차량 번호만으로 연결하지 않고 운행 순서·정류장·시각을 확인했습니다. 0석과 결측을 보존하고, 해당 예측 시점까지 이용 가능한 태그와 좌석 출처를 가공했습니다. |
| [scikit-learn 1.9.1][sklearn] · [BSD-3-Clause][sklearn-license] | `Pipeline`으로 결측 대치, 표준화, `LogisticRegression`을 묶어 학습과 추론의 전처리를 맞췄습니다. | 운행과 날짜를 기준으로 분리한 자료에서 기준선과 모델을 비교했습니다. 학습 표본이 있는 범위, 경보 기준, 판단 보류 규칙과 화면에 전달할 출력을 구현했습니다. |
| [Docker Engine (Moby)][moby] · [Apache-2.0][moby-license], [Docker Compose][compose] · [Apache-2.0][compose-license] | Python 환경과 패키지 버전을 맞추고 웹 서버와 예측기를 한 구성으로 실행하기 위해 선택했습니다. | 모델을 넣은 이미지, 실시간 프로필과 공개 폴더 공유를 구성했습니다. 키와 원본 응답을 웹 공개 경로 밖에 두었습니다. |
| [Apache HTTP Server][httpd] · [Apache-2.0][httpd-license] | 정적 웹과 JSON을 같은 주소에서 제공할 수 있어 공식 `httpd:2.4` 이미지를 사용했습니다. | 공개 폴더만 읽기 전용으로 연결했습니다. HTML·CSS·JavaScript로 재생, 주기 조회, 이전 차량·만료 결과 제거, 보류 안내를 구현했습니다. |

Python 3.14 환경에서는 NumPy로 수치 계산을 지원하고 joblib으로 학습 모델을 저장·로드합니다. 실행 의존성은 [requirements-model.txt](requirements-model.txt)에 고정돼 있습니다. 공식 예제 재현과 서비스 구현 기록은 별도로 남겼습니다. [pandas 예제 재현](docs/pandas-reproduction.md) · [scikit-learn Ubuntu 원본 예제 재현](docs/sklearn-reproduction.md) · [분류 모델 적용](docs/b2-sklearn-oss.md)

## 데이터와 모델 개선

1. **A12 v2 · 과거 좌석 복원.** 태그 시각이 운행기록의 정차 창과 어긋나거나, 일부 시각이 비거나, 후보 차량이 여럿이면 좌석을 연결하기 어려웠습니다. 같은 회차의 앞선 차량 근거와 제한된 시각 창으로 태그를 다시 대조하고, 연결 근거가 불충분한 행은 비워 두었습니다. 평가 고정 후보 3,663행의 좌석 입력 확보는 v1의 2,099행에서 v2의 2,112행으로 늘었습니다. 가공 결과는 18,326개 운행·정류장 후보를 담습니다. [A12 v2 복원 근거](docs/history-recovery-v2.md) · [학습 입력 명세](docs/history-recovery-handoff.md)
2. **B5 · 실시간 좌석 처리.** 이번 응답에서 받은 유효 좌석을 우선합니다. 좌석만 계속 비면 같은 운행의 최신 유효 좌석을 표시하고, 확인한 0석도 새 유효 좌석까지 유지합니다. 운행이 바뀌면 좌석 기록을 초기화합니다. 직접 받은 좌석은 재확인 시각으로 만료를 판단하며, 마지막 유효 위치 응답이 120초를 넘기면 모든 방법이 판정을 보류합니다. [B5 좌석 보완 규칙](docs/b5-live-seat-policy.md)
3. **B6 · 최종 모델 선택.** 기존·개선 좌석 입력과 관측만·관측+추정 학습 정답을 조합한 네 조건을 비교했습니다. 1~6월 학습, 7~8월 검증, 9~10월 평가로 나눴으며 검증·평가에는 직접 관측 정답만 사용했습니다. 개선 입력과 직접 관측 정답을 쓴 `c2_new_observed`는 네 조건 중 검증 운행 가중 F1이 가장 높았습니다. 앞 정류장부터 이어받은 유효 좌석과 경유 정류장 수를 쓸 수 있어 최종 모델로 채택했습니다. 회귀 경보 기준은 0.35입니다. [B6 모델 선택과 비교](docs/b6-a12-retrain.md)

### 안내 범위와 만석 탐지 결과

| 같은 실측 갱신 384개 재생 | 안내한 회귀 결과 | 평일 07~09시 갱신에서 안내 |
| --- | ---: | ---: |
| 기존 B2 모델 A와 기존 처리 | 147/384 (38.28%) | 147/240 (61.25%) |
| 기존 모델 A와 B5 실시간 처리 | 194/384 (50.52%) | 194/240 (80.83%) |
| 최종 B6 조건 2 | **198/384 (51.56%)** | **198/240 (82.50%)** |

안내율은 갱신 중 회귀 결과를 제공한 비율입니다. 재생 자료에서 유효한 첫 도착 좌석을 관측한 11운행은 모두 비만석이어서, 이 자료로 실제 만석 탐지율을 계산할 수 없었습니다. [384건 비교 기록](docs/b6-a12-retrain.md#실측-384건-재생-2026-12-0304)

| 9~10월 과거 자료 평가 | 기존 B2 모델 A | 최종 B6 조건 2 |
| --- | ---: | ---: |
| 전체 평가 후보의 판정 비율 | 52.3% | 65.9% |
| 모든 회귀 모델이 판정한 같은 1,357행에서 맞힌 만석 | 2행 | 4행 |
| 같은 1,357행에서 비만석을 경보 | 4행 | 9행 |
| 같은 평가에서 경보한 실제 만석 운행 | 2/3 | 2/3 |

최종 모델은 판정 범위를 넓혔고 행 단위 오경보도 늘었습니다. 만석 운행 단위의 탐지 결과는 같았습니다. 기존 B2 모델과 비교 실험 파일은 저장소에 보존돼 있습니다. [평가 상세](docs/b6-a12-retrain.md#과거-자료-평가-직접-관측-정답만) · [기존 B2 모델과 기록](models/b2/README.md)

## 설치 및 실행

Git, 웹 브라우저와 Docker Engine·Docker Compose v2가 필요합니다. B7 통합 검증 환경은 Ubuntu 26.04.1 ARM64, Docker 29.1.3, Compose 2.40.3, Apache 2.4.71입니다. Python 대체 실행과 재현에는 Python 3.14를 사용합니다. [Ubuntu용 Docker 설치 문서](https://docs.docker.com/engine/install/ubuntu/)

### 1. 복제 및 공개 폴더 준비

Bash 또는 Zsh에서 실행합니다. 이후 Compose 명령도 같은 터미널의 저장소 루트에서 실행합니다.

```bash
git clone https://github.com/leseok/26-2-oss-busproj.git
cd 26-2-oss-busproj

export BUS_WEB_DIR="$(mktemp -d)"
export BUS_UID="$(id -u)" BUS_GID="$(id -g)"
mkdir -p "$BUS_WEB_DIR/docs/b6-results"
cp index.html app.js style.css "$BUS_WEB_DIR/"
cp docs/b6-results/replay_c2_new_observed.jsonl "$BUS_WEB_DIR/docs/b6-results/"
printf '%s\n' "$BUS_WEB_DIR"
```

### 2. 시뮬레이션 모드

```bash
docker compose up -d web
```

[로컬 시뮬레이션 열기](http://127.0.0.1:8081/)에서 41번째 기록으로 이동하면 실행 화면과 같은 장면을 볼 수 있습니다. 종료 명령은 `docker compose down`입니다.

### 3. 실시간 모드

[버스위치정보 조회][gbis-location]와 [버스노선 경유정류소목록 조회][gbis-stations]에서 사용할 GBIS 키를 저장소 루트의 `.env`에 설정합니다. 등호 뒤에 키를 입력하고 `.env`와 `data/raw/`는 공개 폴더 밖에 둡니다.

```dotenv
GBIS_SERVICE_KEY=
```

```bash
mkdir -p data/raw
docker compose --profile live up -d --build
docker compose --profile live logs --tail=15 predictor
```

[로컬 실시간 화면 열기](http://127.0.0.1:8081/?mode=live)에서 확인합니다. 종료 명령은 `docker compose --profile live down`입니다.

<details>
<summary>Docker 없이 실행</summary>

공개 폴더를 준비한 터미널에서 표준 라이브러리 HTTP 서버를 실행합니다. 시뮬레이션 주소는 <http://127.0.0.1:8000/>입니다.

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory "$BUS_WEB_DIR"
```

실시간 모드는 새 터미널에서 저장소 루트로 이동하고, 위의 `.env`를 준비한 뒤 아래 명령을 실행합니다. `BUS_WEB_DIR`에는 1단계에서 출력한 절대 경로를 넣습니다. 화면 주소는 <http://127.0.0.1:8000/?mode=live>입니다.

```bash
export BUS_WEB_DIR="/공개/폴더의/절대경로"
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-model.txt
python -m src.run_live --output "$BUS_WEB_DIR/latest.json"
```

</details>

### 테스트 및 모델 재현

저장소 루트에서 가상환경을 준비하고 테스트합니다. 모델 재현 결과는 새 임시 폴더에 저장되므로 저장소의 모델·평가 결과를 덮어쓰지 않습니다.

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-model.txt
python -m unittest discover -s tests -v

BUS_REPRO_DIR="$(mktemp -d)"
python -m src.train_a12_conditions \
  --inputs data/processed/6002/a12_b_2026/b_inputs.csv \
  --archived models/b2/seat_model.joblib \
  --artifact "$BUS_REPRO_DIR/a12_conditions.joblib" \
  --report "$BUS_REPRO_DIR/evaluation.json"

python -m src.replay_seat_model \
  --artifact "$BUS_REPRO_DIR/a12_conditions.joblib" --condition c2_new_observed \
  --updates "$BUS_REPRO_DIR/replay.jsonl" --summary "$BUS_REPRO_DIR/replay.json" \
  data/live_validation/2026-12-03.zip data/live_validation/2026-12-04.zip
```

[모델·재생 비교 방법과 체크섬](docs/b6-a12-retrain.md#실행-방법) · [원본 가공 및 재생성 절차](docs/history-recovery-v2.md)

## 검증 결과

| 검증 | 확인된 결과 |
| --- | --- |
| macOS·Ubuntu 테스트 | B7에서 두 환경 모두 단위·회귀 테스트 135개가 통과했습니다. 병합된 최종 `main`에서도 macOS에서 135개가 통과했습니다. |
| Ubuntu 모델 재현 | 평가 JSON 해시와 선택 조건이 일치했습니다. 모델 파일 바이트는 달랐지만 입력 열, 판정 기준과 최소 학습 좌석은 같았습니다. |
| 실제 수집 데이터 재생 | Ubuntu 재생 384건의 차량 선택·판정·보류 사유가 저장본과 일치했습니다. 회귀 점수 최대 차이는 약 `4.44e-16`이었습니다. |
| 가상 응답과 웹 | 좌석 미관측 중 양수·0석 유지, 위치 만료, 조회 실패 알림을 확인했습니다. 실제 수집 384건에는 선택 차량의 좌석 누락 응답이 없었습니다. |
| Docker·Apache | `predictor` 이미지를 재빌드하고 탑재 모델과 선택 조건을 확인했습니다. 컨테이너에서 재생한 384건 중 한 기록으로 만든 `latest.json` 및 웹·시뮬레이션 파일을 Apache가 HTTP 200으로 제공했습니다. |

최종 버전에서 실제 GBIS 키를 사용한 실시간 호출과 Docker에서 제공한 실시간 화면의 직접 브라우저 검증은 미실시입니다. [B7 검증 기록](docs/b7-final-integration.md) · [Ubuntu 로그](docs/b7-results/ubuntu-verify.log) · [Docker·Apache 로그](docs/b7-results/docker-apache.log)

## 프로젝트 한계와 향후 발전 방향

- **만석 표본과 오경보.** 과거 평가의 직접 관측 만석이 3운행뿐이고, 최종 모델의 오경보가 늘었습니다. 안내율 증가만으로 성능 향상을 판단할 수 없습니다.
- **보완 좌석과 점수.** 최근 좌석을 이어 쓰는 동안에 발생한 승하차는 반영되지 않을 수 있습니다. 화면의 위험 점수는 회귀 모델 출력이며 실제 만석 발생 확률로 보정한 수치가 아닙니다.
- **실시간과 적용 범위.** 공개 재생과 가상 응답은 실시간 환경 검증의 일부입니다. 주말·다른 노선으로 적용 범위를 넓히려면 해당 조건의 관측 자료와 검증이 필요합니다.

## 팀원 및 기여

| 담당 | 구현 및 기여 |
| --- | --- |
| A · [@leseok](https://github.com/leseok) | GBIS 수집과 실측 기록 검증, 과거 운행·좌석 분석과 pandas 가공, 차량 추적·실시간 발행, Docker 기본 구성과 프로젝트 관리. [수집 #8][pr8] · [가공 #16][pr16] · [추적 #20][pr20] · [실시간 #35][pr35] · [Docker #40][pr40] · [A12 복원 #46][pr46] |
| B · [@haribo-hub](https://github.com/haribo-hub) | 현재 좌석·과거 만석률 기준선, 모델 학습과 평가, B5 실시간 좌석 보완, B6 최종 모델. C 부재 중 B7의 최종 모델 웹 연동과 Ubuntu·Docker·Apache 통합 검증을 추가로 맡았습니다. [모델 #22][pr22] · [B5 #45][pr45] · [B6 #48][pr48] · [B7 #50][pr50] |
| C · [@UWEISHERE13](https://github.com/UWEISHERE13) | 반응형 UI, 시뮬레이션과 출처 표시, 실시간 갱신 설계·구현, 최종 화면 구조와 보류 안내. C5·C8 원본 커밋은 #50에 포함됐습니다. [시뮬레이션 #28][pr28] · [설계 #32][pr32] · [실시간 웹 #37][pr37] · [화면 #38][pr38] · [C8 #43][pr43] |

### 데이터 출처 및 라이선스

- API 제공기관은 경기도입니다. 수집일, 재생용 ZIP, 관측 범위는 [공개 실측 자료 설명](data/live_validation/README.md)에 기록했습니다. [버스위치정보][gbis-location] · [버스노선 경유정류소목록][gbis-stations]
- 과거 데이터는 경기도의 정류소별 운행 시간 및 잔여 좌석 이력이며 공공누리 제1유형(출처 표시)에 따라 사용했습니다. [경기도 원자료](https://www.data.go.kr/data/15178764/fileData.do) · [가공 자료 설명](data/processed/6002/a12_b_2026/README.md)
- 프로젝트 코드는 [MIT License](LICENSE)를 따릅니다.

[pandas]: https://github.com/pandas-dev/pandas
[pandas-license]: https://github.com/pandas-dev/pandas/blob/main/LICENSE
[sklearn]: https://github.com/scikit-learn/scikit-learn
[sklearn-license]: https://github.com/scikit-learn/scikit-learn/blob/main/COPYING
[moby]: https://github.com/moby/moby
[moby-license]: https://github.com/moby/moby/blob/master/LICENSE
[compose]: https://github.com/docker/compose
[compose-license]: https://github.com/docker/compose/blob/main/LICENSE
[httpd]: https://github.com/apache/httpd
[httpd-license]: https://github.com/apache/httpd/blob/trunk/LICENSE
[gbis-location]: https://www.data.go.kr/data/15080648/openapi.do
[gbis-stations]: https://www.data.go.kr/data/15080662/openapi.do
[pr8]: https://github.com/leseok/26-2-oss-busproj/pull/8
[pr16]: https://github.com/leseok/26-2-oss-busproj/pull/16
[pr20]: https://github.com/leseok/26-2-oss-busproj/pull/20
[pr22]: https://github.com/leseok/26-2-oss-busproj/pull/22
[pr28]: https://github.com/leseok/26-2-oss-busproj/pull/28
[pr32]: https://github.com/leseok/26-2-oss-busproj/pull/32
[pr35]: https://github.com/leseok/26-2-oss-busproj/pull/35
[pr37]: https://github.com/leseok/26-2-oss-busproj/pull/37
[pr38]: https://github.com/leseok/26-2-oss-busproj/pull/38
[pr40]: https://github.com/leseok/26-2-oss-busproj/pull/40
[pr43]: https://github.com/leseok/26-2-oss-busproj/pull/43
[pr45]: https://github.com/leseok/26-2-oss-busproj/pull/45
[pr46]: https://github.com/leseok/26-2-oss-busproj/pull/46
[pr48]: https://github.com/leseok/26-2-oss-busproj/pull/48
[pr50]: https://github.com/leseok/26-2-oss-busproj/pull/50
