![センピ](images/cover.png)

# センピ (Senfi) · 센슈대생을 위한 시간표 앱

[日本語](README.md) | **한국어**

Google Classroom, 학교 포털의 공지 메일, 대학 홈페이지, 시라바스에 흩어진 정보를 **시간표 하나**로 모으는 앱입니다. React Native(Expo) 코드 하나로 iOS·Android·웹을 만들고, 기획부터 디자인·개발·스토어 출시까지 혼자 진행했습니다.

- iOS: [App Store](https://apps.apple.com/app/id6848097447) (2026-12-18 출시)
- 웹: [앱 열기](https://senshu-app.expo.app) · [앱 소개](https://senshu-app.expo.app/about)
- Android: Google Play 비공개 테스트 중

> 학생이 개인으로 만든 비공식 앱이며 専修大学과 관계가 없습니다.
> 이 레포는 포트폴리오용 소개 문서입니다. 앱의 소스 코드는 비공개 레포에 있습니다.

## 화면

| 시간표 | 수업 공지 | 캘린더 |
|:---:|:---:|:---:|
| <img src="images/timetable.png" width="240" alt="휴강·보강·교실 변경이 표시된 주간 시간표"> | <img src="images/notices.png" width="240" alt="Classroom과 포털 공지를 모은 목록"> | <img src="images/calendar.png" width="240" alt="과제 마감과 방학이 표시된 달력"> |

| 수업 상세 | 학과·졸업 요건 |
|:---:|:---:|
| <img src="images/course.png" width="240" alt="회차별 일정과 강의 계획"> | <img src="images/curriculum.png" width="240" alt="학과별 졸업 요건과 단위"> |

화면의 수업·공지·교원 이름은 데모용으로 지어낸 데이터입니다.

## 왜 만들었나

수업 자료와 과제는 Google Classroom에, 휴강과 교실 변경은 학교 포털에, 강의 계획은 시라바스에 있습니다. 오늘 수업이 있는지 알려면 여러 사이트를 번갈아 봐야 했습니다.

Classroom의 수업 정보에 요일과 교시가 적혀 있다는 점에 착안해, 로그인만 하면 시간표가 만들어지고 그 위에 변경 사항이 표시되도록 했습니다.

## 주요 기능

- **시간표 자동 생성**: Classroom 수업으로 시간표를 만들고, 연속 교시와 교원은 공개 시라바스로 채웁니다.
- **휴강·보강·교실 변경**: 공지 문장에서 날짜와 교시를 읽어 해당 칸에 표시합니다.
- **과제와 시험**: 마감이 가까운 미제출 과제를 시간표 위에 모으고, 캘린더에도 표시합니다.
- **알림**: 휴강, 마감, 오늘의 수업, 대학 공지를 알려 줍니다.
- **이수 기록**: 학과별 졸업 요건과 취득 단위를 확인합니다.
- **안내 챗봇**: 등록된 학교 안내에서 질문에 맞는 답을 찾아 줍니다.
- **꾸미기**: 테마, 글꼴, 글자색, 사진·동영상 배경, 다크 모드를 고릅니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| 앱·웹 | TypeScript 6, React 19, React Native 0.88, Expo SDK 58, Expo Router, Reanimated |
| 서버 | Expo Router API Routes, EAS Hosting(Cloudflare Workers) |
| 데이터 | Supabase PostgreSQL, RLS, pg_cron, pgvector |
| 외부 연동 | Google Identity, Classroom·Gmail·Drive API, Web Push, Expo Push |
| AI | Claude API(구조화 출력), OpenAI Embeddings. API 키를 넣으면 켜지는 선택 기능 |
| 품질·배포 | Jest, ESLint, EAS Build·Update·Workflows, GitHub Actions |

## 구조

```mermaid
flowchart LR
  subgraph Device["학생의 기기"]
    App["センピ<br/>iOS · Android · 웹"]
    Local[("기기 저장소<br/>시간표 · 공지 · 기록")]
  end
  subgraph Google["Google"]
    GApi["Classroom · Gmail · Drive"]
  end
  subgraph Server["서버"]
    Api["API Routes<br/>EAS Hosting"]
    Db[("PostgreSQL<br/>Supabase")]
  end
  Univ["대학 홈페이지<br/>공개 시라바스"]
  App <-->|"학생의 권한으로 직접"| GApi
  App <--> Local
  App <-->|"공개 데이터 · 알림 등록"| Api
  Api <--> Db
  Api -->|"간격과 하루 상한을 지켜 요청"| Univ
```

핵심은 **개인 정보와 공개 정보의 길을 나눈 것**입니다. 공지·과제·메일은 기기가 Google에서 직접 받습니다. 서버로 가는 것은 시라바스 검색에 쓰는 수업명·요일·교시와, 웹 알림을 켰을 때의 암호문처럼 꼭 필요한 것뿐입니다. 자세한 그림은 [설계 문서](docs/ko/architecture.md)에 있습니다.

## 해결한 문제

| 문제 | 해결 |
|---|---|
| 서버가 수업 내용을 모르는 상태로 웹 알림을 보내야 함 | 기기에서 암호화한 문구와 보낼 시각만 서버에 맡기고, 받은 기기에서 복호화 |
| 사용자가 늘면 학교 서버의 부담도 늘어남 | 결과를 함께 쓰고, 요청 간격과 하루 상한을 DB 행 잠금으로 서버 전체에서 관리 |
| 공지가 사람이 쓴 자유로운 문장임 | 날짜·교시를 읽되 조건·부정·질문은 제외하고, 항상 원문으로 가는 길을 제공 |
| Gmail 권한 하나 때문에 가입자 모두에게 경고 화면이 나옴 | 가입 때는 경고 없는 권한만 묻고, Gmail은 쓰려는 사람에게만 따로 요청 |

고민한 과정과 선택의 대가는 [기술적 결정](docs/ko/decisions.md)에 정리했습니다.

## 숫자로 보기

2026-12-26 기준입니다.

| 항목 | 값 |
|---|---|
| 첫 PR부터 App Store 출시까지 | 11일 (12/8 → 12/18) |
| 머지한 PR | 102개 |
| 닫은 이슈 | 80개 |
| 자동 테스트 | 1,825개 (116개 파일) |
| TypeScript 코드 | 약 5만 줄 (테스트 제외, 데이터 파일 포함) |

## 문서

- [설계 문서](docs/ko/architecture.md): 시스템 구성, 알림 흐름, 데이터 모델
- [기술적 결정](docs/ko/decisions.md): 문제, 선택, 대가

## 만든 사람

김영훈 · [GitHub @atome9797](https://github.com/atome9797)

© 2026 KIM YOUNGHOON. 이 레포의 글과 이미지를 허락 없이 재사용할 수 없습니다.
