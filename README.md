<div align="center">

<img src="docs/readme/hero.webp" alt="트립버짓 — 같이 쓴 돈은 알아서 나눠지는 여행 가계부" width="100%" />

<br />

**영수증을 찍고, 한마디 하면, 친구는 확인만.**<br />
여행 중 같이 쓴 돈을 줄 단위로 나누고, 혼자 쓴 돈은 말 한 줄로 가계부에 적는 앱

<br />

[![시연 사이트](https://img.shields.io/badge/시연_사이트-hanatour--290--app.vercel.app-5e2bb8?style=for-the-badge&logo=vercel&logoColor=white)](https://hanatour-290-app.vercel.app)

![Node](https://img.shields.io/badge/Node-22+-3a1c82?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-3a1c82?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-3a1c82?style=flat-square&logo=vite&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-4-3a1c82?style=flat-square&logo=hono&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-Opus_5.5-3a1c82?style=flat-square&logo=anthropic&logoColor=white)
![Tests](https://img.shields.io/badge/tests-104_passing-f4b740?style=flat-square)

<sub>2026 SVC Seoul AI 해커톤 · 하나투어 트랙 · 팀 290</sub>

</div>

<br />

## 목차

- [왜 만들었나](#왜-만들었나)
- [시연 흐름](#시연-흐름)
- [핵심 원칙: 읽는 건 AI, 계산은 규칙](#핵심-원칙-읽는-건-ai-계산은-규칙)
- [영수증 분석과 정산 자세히](#영수증-분석과-정산-자세히)
- [AI가 하는 일](#ai가-하는-일)
- [측정 결과](#측정-결과)
- [구조](#구조)
- [시작하기](#시작하기)
- [API 한눈에 보기](#api-한눈에-보기)
- [배포와 운영](#배포와-운영)
- [협업 규칙과 문서](#협업-규칙과-문서)

<br />

## 왜 만들었나

패키지 여행에서 돈 문제는 두 번 생깁니다.

| 언제 | 생기는 일 | 트립버짓이 하는 일 |
| --- | --- | --- |
| **떠나기 전** | 상품가만 보고 예산을 잡지만, 선택관광 · 가이드 경비 · 자유식처럼 가격표에 없는 돈이 따로 나간다 | 상품 문구를 읽어 따로 내는 돈을 **근거 문장과 함께** 찾아 진짜 총비용을 보여 준다 |
| **여행 중** | 저녁 한 번에도 "맥주는 둘만, 생수는 넷이"처럼 나누는 방식이 줄마다 다르다. 통화도 여러 개 | 영수증 사진 + 한마디로 **줄마다 나눌 사람**을 정하고, 몫 계산은 서버 규칙이 한다 |
| **여행 끝** | 결국 얼마 썼는지, 처음 예상과 얼마나 달랐는지 모른다 | 예상 vs 실제를 통화별 · 분류별로 정리한 리포트 |

<br />

## 시연 흐름

> 튀르키예 일주 7박 · 4명(지우 · 하린 · 도윤 · 서준) · 상품가 124만 원.
> 아래 화면은 모두 [시연 사이트](https://hanatour-290-app.vercel.app)를 휴대폰 크기로 캡처한 것입니다.

<img src="docs/readme/flow-before.webp" alt="여행 전: 상품 문구 분석, 하루 생활비, 친구 초대, 여행 중 홈" width="100%" />

<img src="docs/readme/flow-together.webp" alt="같이 낸 돈: 찍고 말하기, 이렇게 나눌까요, 친구 폰에서 맞아요, 정산방" width="100%" />

<img src="docs/readme/flow-after.webp" alt="혼자 쓴 돈과 하루 끝: 말로 적기, 내 지갑, 하루 마감, 여행 리포트" width="100%" />

<details>
<summary><b>전체 16개 화면 목록</b> (주소 뒤에 <code>?step=번호</code> 를 붙이면 그 화면으로 바로 갑니다)</summary>

<br />

| 번호 | 화면 | 누구 폰 | 하는 일 |
| :---: | --- | :---: | --- |
| `0` | 스플래시 | 지우 | |
| `0-1` | 상품 불러오기 | 지우 | 하나투어 상품 링크 · 문구 붙여 넣기 |
| `0-2` | 진짜 총비용 예상 | 지우 | 상품가 + 현지에서 쓸 돈 (예시: 124만 원 → 290만 원) |
| `3` | 하루 생활비 정하기 | 지우 | 도시별 하루 예산 |
| `1` | 친구 초대하기 | 지우 | QR · 카카오톡 · 링크 |
| `2` | 이름 고르기 | 하린 | 초대받은 사람이 자기 이름 선택 |
| `home` | 홈 | 지우 | 오늘 쓸 수 있는 돈, 바로가기 |
| `4` | 찍고 말하기 | 지우 | 영수증 사진 + 한마디 → AI 분석 |
| `5` | 이렇게 나눌까요? | 지우 | 줄마다 나눌 사람, 합계 검사, 사람별 몫 |
| `6` | 맞아요 누르기 | 하린 | 내 몫과 근거 확인 |
| `7` | 정산방 | 지우 | 확인 상태, 지갑에 들어온 돈 |
| `8` | 모자라면 충전 | 서준 | 잔액이 모자랄 때 충전 금액 고르기 |
| `9` | 혼자 쓴 돈은 말로 | 지우 | 말 · 카드 문자 → 지출 하나, 일정의 예정 지출과 연결 |
| `10` | 내 지갑과 가계부 | 지우 | 통화별 잔액, 오늘 쓴 돈 |
| `11` | 하루 마감 | 지우 | 이 속도면 얼마 모자라는지 |
| `12` | 여행 리포트 | 지우 | 예상 vs 실제 진짜 총비용 |

</details>

<br />

## 핵심 원칙: 읽는 건 AI, 계산은 규칙

AI는 **사진과 말을 읽어 구조화된 값으로 바꾸는 일**만 합니다. 나누기 · 환산 · 차감 · 검사는 모두 `packages/shared`의 순수 함수가 하고, 같은 입력이면 늘 같은 답이 나옵니다. AI가 읽은 값이 규칙 검사에 걸리면 틀린 점을 알려 주고 **한 번만** 다시 읽게 하고, 그래도 안 맞으면 사람에게 묻습니다.

<p align="center"><img src="docs/readme/diagram-pipeline.webp" width="460" alt="영수증 사진 → readReceipt → 줄 합 검사 → assignLines → 결제 금액 검사 → 이렇게 나눌까요? → settle" /></p>

<sub>코드: `packages/ai/src/pipeline.js`, `validate.js`, `packages/shared/src/settle.js`</sub>

<br />

## 영수증 분석과 정산 자세히

영수증 사진과 한마디가 "누가 누구에게 얼마"가 되기까지 데이터가 어떻게 바뀌는지 단계별로 적었습니다.

<sub>코드: `apps/api/src/routes/receipts.js`, `packages/ai/src/readReceipt.js` · `assign.js` · `payers.js` · `validate.js` · `pipeline.js`, `packages/shared/src/settle.js`, `apps/api/src/routes/settle.js`</sub>

### 전체 흐름

```mermaid
flowchart TB
    IN["영수증 사진 + 한마디 + 멤버 목록<br/>POST /trips/:tripId/receipts/analyze"] --> V0["① 요청 검사<br/>사진 형식 · 크기, 한마디 길이, 멤버 수"]
    V0 --> R1["② 영수증 읽기 · Claude<br/>사진 → 줄 단위 JSON (zod 스키마)"]
    R1 --> R2["③ 정수 변환 · 코드<br/>소수 금액 → 최소 단위 정수, 단가 계산"]
    R2 --> C1{"④ 영수증 검사<br/>줄 합 = 합계? 수량 × 단가 = 줄 금액?"}
    C1 -->|"틀림 · 1번만"| R1
    C1 -->|"맞음 또는 재시도 끝"| A1["⑤ 줄 배정 · Claude<br/>줄 목록 + 한마디 → 줄마다 나눌 사람 이름"]
    A1 --> A2["⑥ 이름 → 멤버 ID, 결제자 금액 맞추기 · 코드"]
    A2 --> C2{"⑦ 배정 검사<br/>결제자 금액 합, 세금 줄, 중복, 빈 배정"}
    C2 -->|"새로 생긴 오류 · 1번만"| A1
    C2 -->|"맞음 또는 재시도 끝"| Q["⑧ 확인 카드<br/>남은 오류는 질문으로"]
    Q -->|"사용자가 맞아요"| S1["⑨ 정산 · 코드<br/>몫 → 순잔액 → 송금 → 원화 합계"]
```

Claude는 ②와 ⑤에서 **읽는 일**만 하고, 금액을 정수로 바꾸는 일, 검사, 나누기, 송금 계산은 모두 코드가 합니다. 틀리면 이유를 붙여 한 번만 다시 시키고, 그래도 틀리면 추측해서 고치지 않고 사용자에게 묻습니다.

### ① 요청 검사 (`routes/receipts.js`)

| 항목 | 기준 | 어기면 |
| --- | --- | :---: |
| 사진 형식 | jpg · png · webp · gif (Claude 이미지 입력이 받는 형식) | 400 |
| 사진 크기 | 3MB 이하 (base64로 늘어나도 4MB 아래) | 413 |
| 한마디 | 500자 이하 | 400 |
| 멤버 | `[{id, name}]` 1~12명 | 400 |

통과하면 사진을 base64 문자열로 바꿔 Claude에 넘깁니다.

### ② 영수증 읽기 (`readReceipt.js`)

Claude에 사진과 시스템 프롬프트를 보내고, 결과 모양을 zod 스키마로 고정합니다(`betaZodOutputFormat`). 모델은 이 모양의 JSON만 돌려줍니다.

| 필드 | 내용 |
| --- | --- |
| `merchant` | 가게 이름, 없으면 null |
| `currency` | ISO 통화 코드 (₺·TL → TRY, € → EUR) |
| `total` | 최종 합계, 소수 그대로 |
| `lines[]` | 줄마다 `name`(원문), `nameKo`(한국어), `kind`(item · tax), `qty`, `lineTotal`, `source`(그 줄 원문) |
| `paidAt` | 영수증 날짜 · 시각, 없으면 null |
| `category` | 식사 · 선택관광 · 교통 · 쇼핑 등 지출 분류 |

시스템 프롬프트의 규칙은 이렇습니다.

1. 메뉴 · 상품 줄과 세금 줄만 넣고, 소계 · 합계 · 결제수단 · 인사말 줄은 넣지 않습니다.
2. 금액은 영수증에 찍힌 숫자만 씁니다. 유럽식 표기 `2.600,00`은 2600으로 읽고, 추측하지 않습니다.
3. 세금이 가격에 포함됐다고 적혀 있으면(KDV DAHİL 등) 세금 줄을 따로 넣지 않습니다.
4. 카드 번호 · 승인 번호 · 직원 · 손님 이름 같은 개인정보는 어떤 칸에도 옮기지 않습니다.

### ③ 정수 변환 (`toReceipt`)

- 소수 금액에 통화의 소수 자릿수만큼 10을 곱해 정수로 바꿉니다. 자릿수는 `Intl.NumberFormat`으로 구합니다(KRW · JPY 0자리, EUR · TRY 2자리). 예: TRY 2600 → 260000.
- 정수로 바꾸는 이유는 0.1 + 0.2 같은 소수 오차가 정산에서 1원씩 어긋나지 않게 하려는 것입니다.
- **단가는 모델에게 받지 않고 코드가 계산합니다**(줄 금액 ÷ 수량). 나누어떨어지지 않으면 수량을 1로 봅니다. 그래서 다음 단계의 "수량 × 단가 = 줄 금액" 검사가 계산 때문에 틀리는 일이 없고, 걸리면 읽기가 틀린 것입니다.
- 메뉴 줄이 하나도 없거나 합계가 0이면 영수증이 아닌 사진으로 보고 422로 돌려보냅니다. 화면은 다시 찍기 · 직접 입력으로 넘어갑니다.

### ④ 영수증 검사와 다시 읽기 (`validate.js`, `pipeline.js`)

`validate()`는 Claude를 부르지 않는 순수 함수입니다. 틀린 점을 문장 목록으로 돌려줍니다.

| 검사 | 틀리면 |
| --- | --- |
| 줄 금액의 합 = 영수증 합계 | `줄 합계 356000 ≠ 영수증 합계 360000` |
| 줄마다 수량 × 단가 = 줄 금액 | `2번 줄: 3×1200 ≠ 3500` |

틀린 점이 있으면 `explain()`이 두 가지로 바꿉니다.

- **모델에게 줄 힌트**: 최소 단위가 아니라 영수증에 찍힌 단위로. 예: "읽은 줄 금액의 합 3,560 TRY가 영수증 합계 3,600 TRY와 다르다. 빠진 줄이나 잘못 읽은 금액이 있는지 다시 봐 줘"
- **사용자에게 할 질문**: 예: "읽은 줄 합계가 영수증 합계와 달라요. 빠지거나 잘못 읽은 줄이 있는지 확인해 주세요"

힌트를 붙여 **한 번만** 다시 읽힙니다. 다시 읽은 결과가 오히려 비었으면 처음 결과를 씁니다. 한 번으로 정한 이유는 응답 시간과 API 비용 때문입니다.

### ⑤ 줄 배정 (`assign.js`)

Claude에 줄 목록(번호 · 한국어 이름 · 세금 표시)과 멤버 이름, 올린 사람, 한마디를 보냅니다. 모델은 **이름으로** 답합니다.

```json
{
  "payers": [{ "name": "하린", "amount": null }],
  "splits": [{ "lineIndex": 1, "names": ["하린", "도윤"], "source": "맥주는 하린이랑 도윤" }],
  "questions": []
}
```

- 말에서 언급이 없는 줄은 전원이 나눕니다(`source: "기본 1/N"`).
- "누구는 술 빼고"처럼 빼라고 하면 그 줄에서 뺍니다. 메뉴 이름이 현지어여도 한국어 이름으로 판단합니다.
- 말한 메뉴가 영수증에 없거나 어느 줄인지 애매하면 추측하지 않고 `questions`에 넣습니다.
- 세금 줄은 배정하지 않습니다. 세금은 몫 비율대로 서버가 나눕니다.

### ⑥ 이름 → ID, 결제자 금액 맞추기 (`assign.js`, `payers.js`)

모델 답을 코드가 서버 모양으로 바꿉니다.

1. 이름을 멤버 ID로 바꿉니다. **명단에 없는 이름은 버리고** "명단에 없는 이름이 있어요. 누가 낼까요?"라고 묻습니다.
2. 없는 줄 · 세금 줄에 들어간 배정은 버립니다.
3. 결제자 금액은 모델이 읽은 소수를 최소 단위 정수로 바꾼 뒤 `resolvePayers()`가 맞춥니다.

| 결제자 상황 | 처리 |
| --- | --- |
| 한 명 | 합계를 그 사람이 낸 것으로 |
| 금액을 모르는 사람이 한 명 | 합계에서 나머지 사람 금액을 뺀 값 |
| 금액을 모르는 사람이 둘 이상 | 추측하지 않고 금액 null + "각각 얼마 냈는지 알려 주세요" |
| 같은 사람이 두 번 나옴 | 금액을 합침 |

### ⑦ 배정 검사와 다시 정하기

④의 검사에 배정 · 결제자 검사를 더해 다시 돌립니다.

| 검사 | 이유 |
| --- | --- |
| 결제자가 낸 금액 합 = 영수증 합계 | 여러 명이 나눠 낸 경우 금액이 맞아야 정산이 맞음 |
| 금액을 모르는 결제자가 없음 | 모르면 맞는지 알 수 없음 |
| 세금 줄은 배정하지 않음 | 세금은 몫 비율대로 나눔 (정산 규칙과 같은 규칙) |
| 같은 줄이 두 번 배정되지 않음 | 정산은 줄마다 첫 배정만 써서, 두 번째 배정은 말없이 버려짐 |
| 낼 사람이 없는 배정 없음 | 빈 배정은 나눌 수 없음 |
| 배정된 사람은 모두 멤버 | 모르는 ID 방지 |

배정이 안 된 줄은 기본 1/N이라 오류가 아닙니다. **배정 단계에서 새로 생긴 오류만** 골라 힌트를 붙여 한 번 다시 정하게 합니다. 영수증 읽기 오류는 배정을 다시 해도 바뀌지 않기 때문입니다.

### ⑧ 확인 카드

그래도 남은 오류는 질문으로 바꿔 "이렇게 나눌까요?" 화면에 띄웁니다. 같은 내용의 질문이 두 번 뜨지 않게 겹치는 질문은 하나로 합칩니다. 분석 결과는 초안일 뿐이고, 정산에 넣는 건 사용자가 확인한 뒤입니다.

### ⑨ 정산 (`packages/shared/src/settle.js`)

정산 API(`POST /settle`)는 서버에 저장하지 않고 보낸 지출 목록으로 계산만 합니다. 계산 전에 `checkExpense()`로 결제자 금액 합, 줄 합, 세금 줄 배정, 정산방에 없는 멤버를 다시 검사하고, 틀리면 422로 돌려보냅니다.

**몫 계산 (`expenseShares`)**

1. 메뉴 줄마다 배정된 사람끼리 나눕니다. 배정이 없는 줄은 전원이 나눕니다.
2. "안 갔어요"를 누른 사람은 빼고 남은 사람끼리 나눕니다. 줄에 배정된 사람이 모두 빠지면 남은 사람 전원이 나눕니다.
3. 세금과 줄 합계에 안 잡힌 금액은 각자 메뉴 몫의 비율대로 나눕니다.
4. 최소 단위로 내림하고, 남는 금액은 가장 많이 낸 결제자가 부담합니다. 그래서 **몫의 합은 항상 영수증 합계와 정확히 같습니다.**

**송금 (`settle`, `minTransfers`)**

1. 통화별로 따로 계산합니다(원화로 묶지 않음). 순잔액 = 낸 돈 − 내 몫.
2. 받을 사람과 보낼 사람을 큰 금액부터 짝지어 송금 목록을 만듭니다. 이 방식은 탐욕(greedy) 방식이라 송금 횟수 최소를 보장하지는 않습니다.
3. 결제일 환율로 사람별 원화 합계(내 몫, 내가 낸 돈)를 냅니다. 환율이 없는 외화 지출은 원화 합계에서 빼고 `missingFx`에 따로 남겨 알려 줍니다. 아직 확인이 끝나지 않은 지출은 `pendingIds`로 돌려줍니다.

### 예시로 따라가 보기

<sub>설명용으로 만든 숫자입니다 (평가 데이터 아님).</sub>

멤버 하린 · 도윤 · 서준, 올린 사람 하린, 한마디 "맥주는 하린이랑 도윤, 내가 다 냈어"

| 영수증 줄 | 읽은 값 | 정수 |
| --- | --- | ---: |
| 3 x TESTİ KEBABI 7.800,00 | item, qty 3, 7800 | 780000 |
| 2 x EFES 400,00 | item, qty 2, 400 | 40000 |
| KDV 820,00 | tax | 82000 |
| 합계 9.020,00 | | 902000 |

- 배정: 케밥은 말이 없어 3명 1/N, 맥주는 하린 · 도윤, 결제자는 하린 1명이라 902000 전부
- 몫

| | 메뉴 몫 | 세금 비율을 더한 몫 |
| --- | ---: | ---: |
| 하린 | 260000 + 20000 = 280000 | 308000 |
| 도윤 | 260000 + 20000 = 280000 | 308000 |
| 서준 | 260000 | 286000 |
| 합 | 820000 | **902000** (영수증 합계와 같음) |

- 송금: 도윤 → 하린 3,080 TRY, 서준 → 하린 2,860 TRY

<br />

## AI가 하는 일

| 기능 | 입력 → 출력 | 코드 | 요구사항 |
| --- | --- | --- | :---: |
| **진짜 총비용** | 상품 문구 → 따로 내는 돈 항목 + 근거 원문 + 환율 | `packages/ai/src/estimate.js` | FR-001 |
| **영수증 읽기** | 사진 → 메뉴 · 수량 · 금액 · 세금 줄, 현지어 메뉴 번역 | `readReceipt.js` | FR-007 |
| **말로 나누기** | 줄 목록 + 한마디 → 줄마다 나눌 사람, 결제자 여러 명 | `assign.js`, `payers.js` | FR-008 |
| **검사 후 다시 읽기** | 서버가 찾은 틀린 점 → 1회 재시도, 그래도 틀리면 질문 | `pipeline.js`, `validate.js` | FR-009 |
| **말 · 카드 문자 기록** | "케밥 600리라 내가 냈어" / 승인 · 취소 문자 → 지출 하나 + 분류 | `record.js` | FR-015 · 016 · 018 |
| **예정 지출 연결** | 기록 ↔ 일정의 예정 항목(선택관광 등) 후보 찾기 → 사용자가 "맞아요" | `embed.js`, `planMatch.js`, `rerank.js` | 추천 2 |

### 쓰는 모델과 설정

| 항목 | 값 |
| --- | --- |
| 생성 모델 | `claude-opus-5-5` (`.env`의 `AI_MODEL`로 바꿈, 코드 수정 없음) |
| 결과 형식 | 구조화 출력 — zod 스키마로 고정 (`client.beta.messages.parse` + `betaZodOutputFormat`) |
| 추론 강도 | `effort: low` |
| 거절 대비 | `fallbacks: "default"` — 모델이 거절하면 서버가 다른 모델로 한 번 더 |
| 임베딩 모델 | `Xenova/multilingual-e5-small` (ONNX · 8비트 · 384차원), 서버 안에서 실행, API 비용 없음 |
| 요청 수 제한 | Claude를 부르는 API는 기기당 분당 30회, 나머지는 분당 300회 (`apps/api/src/lib/rateLimit.js`) |

### 예정 지출 연결은 어떻게 동작하나

<p align="center"><img src="docs/readme/diagram-plan-match.webp" width="460" alt="기록 이름과 예정 항목을 e5 임베딩으로 비교, 규칙이 애매하면 Claude 재순위, 마지막은 사용자가 맞아요" /></p>

- 이 모델은 관계없는 항목끼리도 유사도가 0.77 안팎이라, 고정 문턱 대신 **같은 상품 항목 평균보다 얼마나 높은가**를 봅니다 (항목 5개 이상일 때).
- 여러 문장을 한 번에 넣으면 길이 맞춤 때문에 값이 최대 0.003 흔들려서, 문장을 하나씩 계산하고 최근 3,000개를 기억합니다.
- 연결은 언제나 **후보**일 뿐이고, 사용자가 눌러야 기록됩니다.

자세한 근거는 [docs/모델선정.md](docs/모델선정.md)에 있습니다.

<sub>그림 원본(mermaid): [docs/readme/diagrams](docs/readme/diagrams)</sub>

<br />

## 측정 결과

### 예정 지출 연결 — 105건, 상품 5개, 통화 6종

직접 만든 예시 데이터입니다 (튀르키예 · 다낭 · 이탈리아·스위스 · 홋카이도 · 몽골, 연결 없음 36건 포함). 처음 보는 상품에서의 성능을 보려고 **상품 하나씩 빼고 값을 정하는 교차검증**으로 쟀습니다.

| 방식 | 정답률 | 잘못 연결 |
| --- | ---: | ---: |
| 이전 (절대 점수) | 83% (87/105) | 3건 |
| 규칙: 상대 점수 + 글자 겹침 | **89%** (93/105) | **0건** |
| + Claude 재순위 (애매한 것만) | **96~97%** (101~102/105) | **0건** |

<sub>`npm run eval:match -- --cv --rerank` · 2026-11-05 · 남은 오류는 모두 "못 찾음"이고 잘못 이어 붙인 것은 없습니다</sub>

### 영수증 읽기 + 말로 나누기

| 세트 | 줄 금액 일치 | 합계 일치 | 배정 정답 | 평균 시간 |
| --- | ---: | ---: | ---: | ---: |
| 평가 영수증 1장 (`packages/ai/eval/cases/001`) | 100% | 100% | 100% | 7.6초 |

<sub>`npm run eval` · 2026-11-04 · 아직 1장이라 정확도를 일반화할 수 없습니다. 요구사항 목표는 영수증 10장 × 말 2개입니다</sub>

### 운영 서버 응답 시간 (2026-11-05)

| API | 시간 |
| --- | ---: |
| 영수증 사진 + 한마디 분석 | 7.1초 |
| 말 · 카드 문자 → 지출 | 2.2~2.7초 |
| 예정 지출 연결 (규칙으로 끝날 때 / Claude 재순위) | 0.4초 / 1.9초 |
| 정산 · 환율 | 0.3~1.1초 |
| 임베딩 모델 첫 로드 (새 서버) | 약 6초 |

<sub>새 서버의 첫 로드는 앱을 열 때 `GET /api/match/warm` 으로 미리 해 두어, 보통은 사용자가 기다리지 않습니다</sub>

<br />

## 구조

| 폴더 | 내용 | 브랜치 |
| --- | --- | :---: |
| `apps/web` | React 19 + Vite 8 · v5 Figma 화면 16개. `screens/` 화면 하나 = 파일 하나, `api.js` 서버 호출, `dinner.js` 영수증 결과 → 화면 모양, `format.js` 금액 · 분류 표기 | `feat/fe` |
| `apps/api` | Hono 4. 로컬은 Node 서버, 배포는 Vercel 함수로 같은 앱을 씀. `routes/` 기능별 API, `lib/` 환율 · 요청 수 제한 · 로그 · 배포본으로 넘기기 | `feat/be` |
| `packages/shared` | zod 스키마, 정산 · 예산 · 연결 규칙. AI 없는 순수 함수 | `feat/be` |
| `packages/ai` | Claude 호출, e5 임베딩, `eval/` 정확도 측정 세트 | `feat/ai` |
| `api/index.js` | Vercel 함수 진입점 | |
| `docs` | API 계약 · 모델 선정 · 협업 규칙 · 진행보고서 · README 이미지 | 모두 |

<p align="center"><img src="docs/readme/diagram-architecture.webp" width="100%" alt="apps/web → apps/api(Vercel) → packages/ai · packages/shared, Anthropic API, Frankfurter 환율" /></p>

`/settle*` · `/budget` · `/report`는 서버에 저장하지 않고 **보낸 데이터로 계산만** 합니다. 시연은 한 기기에서 하므로 지출 · 지갑 데이터는 화면이 들고 있습니다 (요구사항 AVL-004).

<br />

## 시작하기

Node 22 이상이 필요합니다.

```bash
npm install
cp .env.example .env     # ANTHROPIC_API_KEY 채우기
npm run dev              # web http://localhost:5173 · api http://localhost:8787/api/health
```

> **API 키가 없다면?** `.env`의 `AI_UPSTREAM`에 배포본 주소(`https://hanatour-290-app.vercel.app/api`)를 넣으면 `/estimate` · `/record` 요청을 배포본으로 넘깁니다. 정산 · 환율 같은 계산은 키 없이도 로컬에서 돌고, 영수증 분석 · 예정 지출 연결은 키가 있어야 합니다.

| 명령 | 하는 일 |
| --- | --- |
| `npm run dev` | web + api 같이 실행. 저장하면 화면은 바로 새로 그려지고 api는 재시작 |
| `npm run lint` | 린트 (oxlint) |
| `npm test` | 테스트 (node:test) |
| `npm run build` | 화면 빌드 (`apps/web/dist`) |
| `npm run eval` | 영수증 읽기 · 나누기 정확도 |
| `npm run eval:sentences` | 말 · 카드 문자 정확도 |
| `npm run eval:match -- --cv --rerank` | 예정 지출 연결 정확도 (교차검증 + Claude 재순위) |

<details>
<summary><b>환경변수</b></summary>

<br />

| 이름 | 쓰는 곳 | 설명 |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | packages/ai | Claude 호출 키. 없으면 `AI_UPSTREAM`이 있는 요청만 배포본으로 넘어감 |
| `ANTHROPIC_WORKSPACE_ID` | packages/ai | 작업공간 키일 때만 |
| `AI_MODEL` | packages/ai | 비우면 `claude-opus-5-5` |
| `AI_UPSTREAM` | apps/api | 키가 없을 때 `/estimate` · `/record`를 넘길 배포본 API. 키가 있으면 안 씀 |
| `AI_RATE_LIMIT` · `API_RATE_LIMIT` | apps/api | 분당 요청 한도 (기본 30 · 300) |
| `PORT` · `CORS_ORIGIN` · `LOG_LEVEL` | apps/api | 로컬 개발용. `LOG_LEVEL=debug`면 응답 JSON 전체를 로그로 |

`.env`는 절대 커밋하지 않습니다. 공개 저장소라서 키를 실수로 올렸으면 바로 폐기하고 새로 발급합니다.

</details>

<details>
<summary><b>실시간으로 보기</b></summary>

<br />

`npm run dev` 터미널에 API 요청마다 아래처럼 찍힙니다.

```
[api] → POST /api/record
[api] ← 200 1.90s /api/record {"name":"괴레메 열기구","category":"선택관광","amount":320,"currency":"EUR", …}
[api] → POST /api/match/plan
[api] ← 200 0.32s /api/match/plan {"candidates":[{"idx":1,"sim":0.885,"amountMatch":true,"by":"rule"}], …}
```

</details>

<br />

## API 한눈에 보기

기본 주소는 `http://localhost:8787/api`(배포: `https://hanatour-290-app.vercel.app/api`)입니다. 금액은 최소 단위 정수입니다 (TRY 600.00 → `60000`, KRW 5,000 → `5000`).

| 메서드 | 경로 | 하는 일 | AI |
| --- | --- | --- | :---: |
| `GET` | `/health` | 서버 확인 | |
| `POST` | `/estimate` | 상품 문구 → 따로 내는 비용 항목 + 환율 | ✦ |
| `POST` | `/record` | 말 · 카드 문자 → 지출 하나 + 분류 | ✦ |
| `POST` | `/trips/:tripId/receipts/analyze` | 영수증 사진 + 한마디 → 줄 · 나눌 사람 · 검사 결과 | ✦ |
| `POST` | `/match/plan` | 기록 ↔ 예정 항목 연결 후보 | ✦ |
| `GET` | `/match/warm` | 임베딩 모델 미리 불러 두기 | |
| `GET` | `/fx` | 결제일 환율 | |
| `POST` | `/settle` | 지출 목록 → 통화별 정산 · 원화 합계 | |
| `POST` | `/settle/wallets` · `/settle/wallets/replay` | 지갑 자동 차감 · 현금 주고받기 | |
| `POST` | `/settle/day` | 하루 끝 요약 · 이 속도면 모자라는 금액 | |
| `POST` | `/settle/duplicates` | "같은 결제인가요?" 중복 후보 | |
| `POST` | `/budget` · `/report` | 하루 예산 · 예상 vs 실제 진짜 총비용 | |

<sub>✦ = Claude를 부르는 API (분당 30회 제한). 요청 · 응답 형식과 오류 코드는 [docs/api.md](docs/api.md)</sub>

<br />

## 배포와 운영

| 항목 | 내용 |
| --- | --- |
| 주소 | https://hanatour-290-app.vercel.app |
| 방식 | `main`에 합치면 Vercel이 자동 배포. 화면은 `apps/web/dist`, API는 `api/index.js` 함수 하나 (`vercel.json`) |
| 함수 | 최대 60초. 함수 크기를 줄이려고 onnxruntime의 macOS · Windows · ARM 바이너리는 뺌 |
| 확인 | `/api/health`가 `{"ok":true}`면 새 버전 |
| 안전장치 | 기기당 요청 수 제한, 영수증이 아닌 사진은 422 → 다시 찍기, AI가 늦으면 25초 뒤 안내 |

<br />

## 협업 규칙과 문서

```
main      ← 항상 돌아가는 상태. 바로 push 금지, PR + CI(lint · test · build) 통과해야 합쳐짐
├ feat/fe ← 화면 (apps/web)
├ feat/be ← 서버 (apps/api, packages/shared)
└ feat/ai ← AI (packages/ai)
```

커밋 메시지는 `[Add]` · `[Fix]` · `[Refactor]` · `[Docs]` · `[Chore]` 접두어 + 한국어로 씁니다.

| 문서 | 내용 |
| --- | --- |
| [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) | 브랜치 · 커밋 · PR · 비밀값 규칙 |
| [docs/api.md](docs/api.md) | API 계약 (요청 · 응답 · 오류) |
| [docs/모델선정.md](docs/모델선정.md) | 모델 비교 · 임베딩 측정 · 재현 방법 |
| [docs/진행보고서](docs/진행보고서) | 1~4차 진행 보고 |

<br />

<div align="center">

<img src="apps/web/public/v5/mascot.png" width="72" alt="트립버짓 마스코트" />

<sub>팀 290 · 2026 SVC Seoul AI 해커톤 하나투어 트랙</sub>

</div>
