# SentriX Dashboard

[SentriX 전체 소개](https://github.com/seNNTRIX) · [시스템 아키텍처](https://github.com/seNNTRIX/.github/blob/main/docs/architecture.md) · [검증 결과](https://github.com/seNNTRIX/.github/blob/main/docs/validation.md)

Kubernetes MSA 환경의 상태와 장애 원인 후보를 확인하는 React + Vite 대시보드입니다. 환경 전체의 이상 여부에서 시작해 서비스·호출 경로의 근거 지표, 트레이스, 로그로 조사 범위를 좁힙니다.

> 전시 통합 구현은 [`feat/backend-integration`](https://github.com/seNNTRIX/sentrix-dashboard/tree/feat/backend-integration) 브랜치에 있습니다. `main`의 화면 코드는 초기 API 연결 단계입니다. 아래 기능과 실행 방법은 전시 통합 브랜치를 기준으로 설명합니다.

![첫 경보와 후보별 근거 지표](https://raw.githubusercontent.com/seNNTRIX/.github/main/assets/incident-pod.png)

## 화면 구성

| 화면 | 기능 |
|---|---|
| 개요 | 서비스별 RED 지표, 환경 이상점수, 장애 구간과 최근 장애 |
| Service map | 호출 관계 탐색, 선택 서비스의 연결과 관측값 |
| 장애 목록·상세 | 첫 경보와 분석 시점 선택, 원인 후보, 근거 그래프 |
| 서비스 상세 | 선택한 서비스의 요청·오류·지연·자원 지표 |
| Explore / Trace | 서비스·기간 검색, 요청별 span waterfall |
| Explore / 로그 | 서비스 선택, 검색 조건, 로그 건수와 결과 |
| Explore / 로그 의미 공간 | 실시간 의미 분포와 저장된 주입 실험 비교 |
| 모델 평가 | 공개 데이터 교차검증과 운영 주입 결과의 조건별 표시 |
| 설정 | 환경과 관측 데이터 소스 설정·연결 확인 |

```mermaid
flowchart LR
  U[사용자: 환경·서비스·기간 선택] --> V[React 화면]
  V --> A[API 요청 및 데이터 변환]
  A --> C[Core REST API]
  C --> D[관측값·저장된 분석 결과]
  D --> V
  V --> I[장애 상세]
  I --> E[관련 지표·Trace·로그]
```

환경 이상점수는 환경 전체의 값이며 서비스별 원인 점수와 다릅니다. 장애 상세는 모델 서버가 선택한 후보 유형과 분석 근거를 표시합니다. 프론트에서 서로 다른 점수를 섞어 원인 순위를 새로 만들지 않습니다.

## 실행

Node.js 18.20 이상과 실행 중인 Core API가 필요합니다.

```sh
git clone --branch feat/backend-integration https://github.com/seNNTRIX/sentrix-dashboard.git
cd sentrix-dashboard
npm ci
npm run dev
```

브라우저의 `/api/v1` 요청은 개발 프록시를 거쳐 기본 `http://127.0.0.1:8080`으로 전달됩니다. 다른 주소를 쓰려면 `.env`에 `SENTRIX_API_TARGET=http://127.0.0.1:8080`을 설정하고 개발 서버를 다시 실행합니다.

환경을 등록한 뒤 데이터 소스를 연결하고 서비스를 선택합니다. 관측 저장소에 데이터가 없으면 빈 상태나 조회 오류를 표시하며, 운영 화면에 예시 사고나 임의 생성 시계열을 채우지 않습니다.

## 배포

```sh
npm run build
```

정적 파일은 `dist/`에 생성됩니다. 배포 웹서버는 `/api`를 Core로 전달해야 합니다. Vite 개발 프록시 설정은 정적 호스팅에 포함되지 않습니다. `/display` 공개 전시 경로에는 조회 전용 프록시를 사용하며 주입·설정 변경·실시간 원문 로그는 공개하지 않습니다.

Vercel의 초기 디자인 화면은 전시 서버의 실시간 연결을 보장하는 주소가 아닙니다. 현재 공개 데모 서버는 종료된 상태입니다.

## 개발과 검증

```sh
npm test
npm run build
# 개발 서버 실행 후 브라우저 검사
npx playwright install chromium
npm run test:browser
npm run test:api-ui
```

`src/screens.jsx`에는 디자인 원본에서 변환한 화면과 실제 API 슬롯이 함께 있습니다. `src/live/`는 조회와 데이터 변환, `src/components/`는 공통 탐색 요소를 담당합니다. `design/`의 원본으로 덮어쓰면 API 연결이 사라질 수 있으므로 디자인 생성 작업은 별도 파일에서 검토합니다.

시간 범위 변경, 서비스 전환, 늦게 도착한 이전 응답, null과 실제 0의 구별, 조회 실패를 함께 검사합니다. 브라우저 검사의 모의 API 응답은 테스트용이며 실제 장애 주입 결과와 구분합니다.
