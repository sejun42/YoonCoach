# YoonCoach

운동 세트와 기구 세팅, 체중, 식단을 날짜별로 기록하는 앱입니다. 휴대폰이나 PC에서 회원가입 또는 로그인한 뒤 하단의 **체중**, **운동**, **설정** 탭을 이용하세요. [앱 열기](https://yoon-coach.vercel.app)

## 운동 한 번 기록하기

1. **운동 → 캘린더**에서 운동한 날짜를 누릅니다. **운동 추가**에서 종목을 검색하거나 부위별로 고른 뒤 **선택 완료**를 누릅니다. 목록에 없는 종목은 **직접 종목 만들기**에서 이름, 기구, 부위를 입력합니다.
2. 각 세트에 **무게(kg)**와 **횟수**를 입력하고, 수행하면 오른쪽 체크박스를 누릅니다. 맨몸 운동은 추가 중량을 `0`으로 입력합니다. 체크하면 수행량에 집계되고 휴식 타이머가 시작됩니다.
3. 입력을 멈추면 약 **5초 후 자동 저장**됩니다. 바로 저장하려면 **운동 기록 저장**을 누릅니다. 운동을 마친 뒤 **오늘 기록 복사**를 누르면 수행한 세트와 메모를 GPT 채팅에 붙여넣을 수 있습니다.

| 운동 중 하고 싶은 일 | 조작 방법 |
| --- | --- |
| 사이에 드랍세트나 미니세트 넣기 | 기준 세트를 오른쪽으로 밀고 **추가**를 누른 뒤 유형을 고릅니다. 새 세트는 바로 아래에 들어갑니다. |
| 같은 무게와 횟수로 한 세트 더 하기 | 해당 줄의 복사 아이콘을 누릅니다. 세트를 삭제하려면 왼쪽으로 밀고 **삭제**를 누릅니다. |
| RIR과 착용 장비 기록하기 | 세트 번호를 누르고 남은 가능 횟수(RIR 0~5), 벨트·스트랩·슬리브·랩을 선택합니다. |
| 머신 위치와 세팅 기억하기 | 종목 카드의 **헬스장**에서 기구가 있는 지점을 복수 선택합니다. **ⓘ**에서 안장 높이, 가슴 패드 또는 직접 추가한 항목을 기록합니다. |
| 기구가 사용 중일 때 운동 바꾸기 | 카드 아래 교체 아이콘에서 대체 종목을 고릅니다. 그 옆 **+**는 현재 카드 바로 아래에 다른 종목을 추가합니다. |
| 세트를 기록하지 못한 날 표시하기 | **오늘의 대표 부위 → 부위 직접 체크**에서 최대 두 부위를 선택합니다. 캘린더는 직접 선택한 부위를 먼저 표시하고 남는 자리를 수행 세트에서 채웁니다. |
| 지난번보다 늘었는지 확인하기 | 종목 카드의 그래프 아이콘을 누릅니다. 최고 중량, 같은 무게에서의 횟수, 총 볼륨을 운동일별로 볼 수 있습니다. |

## 루틴 저장과 공유

운동 순서와 세트를 구성한 뒤 **루틴으로 저장**을 누르고 이름을 붙입니다. 다음 운동일에는 **루틴 불러오기 → 내 루틴**에서 선택합니다. 친구에게 보내려면 내 루틴 옆 공유 아이콘을 눌러 QR 코드를 보여주거나 링크를 복사하세요. 친구는 링크를 열고 로그인한 뒤 자신의 루틴으로 가져올 수 있습니다.

## GPT가 짠 루틴 가져오기

1. **설정 → 기록 관리 → 운동 데이터 CSV 다운로드**에서 파일을 받아 GPT 채팅에 첨부합니다.
2. 운동할 날짜를 열고 **GPT 루틴 붙여넣기 → GPT 요청문 복사**를 누릅니다. 복사한 요청문을 같은 채팅에 보내면 앱에 붙여넣을 형식으로 루틴을 받을 수 있습니다.
3. 답변을 **추천 루틴** 칸에 붙여넣고 미리보기를 확인합니다. 각 줄은 `종목명|중량kg|횟수|세트유형|세트수` 순서입니다. CSV에 있는 정확한 종목명이나 종목 ID를 쓰고 숫자에는 단위를 붙이지 않습니다.

```text
바벨 플랫 벤치프레스|80|8|일반|2
바벨 플랫 벤치프레스|60|10|드랍세트|1
```

빈 날짜에는 **이 날짜에 추가**를 누릅니다. 계획을 수정할 때는 **하루 전체 루틴**을 붙여넣고 **이 날짜의 계획 교체**를 누르세요. 이미 완료한 세트의 실제 무게와 횟수는 보존됩니다. 쉬는 날에는 같은 창에서 **이 날짜의 미수행 계획 비우기**를 누릅니다.

## 체중과 식단 기록하기

- **체중** 탭에서 날짜와 체중(kg)을 입력하고 **기록 저장**을 누릅니다. 같은 날짜의 기록을 고르면 수정할 수 있고, 아래 그래프에서 추이를 확인할 수 있습니다.
- **체중 → 칼로리**에서 식단을 정리한 한 줄을 **마감 기록**에 붙여넣습니다. **기록 확인**에서 날짜, 칼로리, 탄수화물·단백질·지방을 확인한 뒤 **마감 저장**을 누릅니다.
- 운동·체중·식단·코칭 기록을 함께 내려받으려면 **설정 → 기록 관리 → 전체 기록 다운로드**를 사용합니다.

[![Live Demo](https://img.shields.io/badge/Live-yoon--coach.vercel.app-00C853)](https://yoon-coach.vercel.app)
![Next.js](https://img.shields.io/badge/Next.js-App%20Router-000000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-React%2019-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-Data%20Layer-2D3748?logo=prisma)

---

## October 2026 Workout Journal

Calendar dates now open a full workout journal with exercise sets, editable body
tags, machine settings, personal routines, and exercise-specific progress charts.
See [workout journal notes](docs/2026-10-workout-journal.md) for behavior, data
migration, and verification instructions.

## September 2026 Update

The main app now focuses on three tabs: weight, workout body parts, and settings.
Existing diet and coaching history remains accessible from Settings. See
[the tracker refresh notes](docs/2026-09-tracker-refresh.md) for the additive
database upgrade, performance changes, and isolated browser tests.

## Overview

YoonCoach is a full-stack PWA for nutrition coaching and body-weight management.

The app helps a user:

- set a goal and onboarding profile
- calculate an initial calorie and macro plan
- record daily weigh-ins and adherence
- review progress over time
- receive weekly plan adjustments
- optionally generate AI-assisted coaching summaries

The project is designed around practical dieting workflows rather than generic calorie logging. The core logic emphasizes adaptive targets, simple daily input, and guardrails that keep recommendations from becoming too aggressive.

## Product Flow

```text
Onboarding
   |
   v
Initial plan calculation
   |
   v
Daily weigh-ins + adherence check-ins
   |
   v
Dashboard / graphs / history
   |
   v
Weekly coaching evaluation
   |
   +--> keep current plan
   +--> increase calories
   `--> decrease calories
```

## Key Features

| Feature | Details |
| --- | --- |
| Onboarding wizard | Collects profile, activity level, and goal information |
| Initial planning | Computes calorie and macro targets from BMR/TDEE-based logic |
| Daily check-ins | Records weight and adherence in a lightweight daily workflow |
| Weekly adjustment | Re-evaluates targets from trend data and consistency signals |
| Coaching history | Stores applied or suggested coaching outputs |
| Optional AI coaching | Uses OpenAI output when configured |
| Notifications | Includes push-subscription endpoints and scheduled reminder hooks |
| PWA support | Manifest and service worker included for installable mobile experience |

## Repository Layout

```text
YoonCoach/
|- src/app/
|  |- page.tsx                       # Main dashboard/home
|  |- onboarding/page.tsx           # Onboarding flow
|  |- graph/page.tsx                # Progress graphs
|  |- coaching/page.tsx             # Coaching UI
|  |- settings/page.tsx             # User settings
|  `- api/
|     |- auth/                      # Login / signup / logout
|     |- plan/                      # Current plan and initialization
|     |- weighins/                  # Weight tracking
|     |- checkins/                  # Daily adherence logging
|     |- coaching/                  # Coaching history / runs / cron
|     `- push/                      # Push subscription and daily cron hooks
|- src/components/                  # UI modules such as dashboard, wizard, graph, coaching
|- src/lib/
|  |- calculations.ts               # BMR, TDEE, macros, rate calculations
|  |- services/coaching.ts          # Coaching decision logic and AI integration
|  |- db.ts                         # Prisma client
|  `- schemas.ts                    # Validation rules
|- prisma/
|  |- schema.prisma                 # User, profile, plan, weigh-in, coaching models
|  `- migrations/
|- public/
|  |- manifest.webmanifest
|  `- sw.js
`- package.json
```

## Technical Notes

### Calculation layer

`src/lib/calculations.ts` includes the core nutrition math:

- BMR estimation
- TDEE estimation from activity level
- calorie floor logic
- macro target calculation
- weekly rate calculations
- initial plan generation

### Coaching layer

`src/lib/services/coaching.ts` combines:

- recent weigh-in trends
- adherence quality
- intake completeness
- plan phase (`calibration`, `cut`, `bulk`)
- fallback deterministic coaching
- optional OpenAI-assisted structured output

### Data model

The Prisma schema currently models:

- users and profiles
- active/inactive plans
- weigh-ins
- daily check-ins
- coaching logs
- push subscriptions
- user settings

## Tech Stack

- Next.js App Router
- React 19
- TypeScript
- Prisma
- Zod
- Tailwind CSS
- Web Push
- OpenAI API (optional)

## Getting Started

### Install

```bash
git clone https://github.com/sejun42/YoonCoach.git
cd YoonCoach
npm install
```

### Environment setup

```bash
cp .env.example .env
```

Common variables used by the project include:

- `DATABASE_URL`
- `AUTH_SECRET`
- `OPENAI_API_KEY`
- `OPENAI_MODEL`
- `WEB_PUSH_PUBLIC_KEY`
- `WEB_PUSH_PRIVATE_KEY`
- `WEB_PUSH_EMAIL`

Before running migrations, make sure your database configuration matches the Prisma schema and your target environment.

### Database and dev server

```bash
npm run prisma:generate
npm run prisma:migrate
npm run dev
```

Then open `http://localhost:3000`.

## Why This Project Is Different

YoonCoach is not just a calorie calculator UI. The repository also contains:

- plan-phase-aware coaching logic
- automatic weekly adjustment rules
- adherence-sensitive fallback coaching
- API routes for cron-triggered coaching and push reminders
- a PWA shell intended for real daily use

That makes it a more complete product experiment in behavior change and nutrition tooling rather than a static macro calculator.

## Contact

- Sejun Yoon — [sejun1324@gmail.com](mailto:sejun1324@gmail.com)
- GitHub — [@sejun42](https://github.com/sejun42)
