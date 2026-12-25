# 설계 문서

[← README](../../README.ko.md) · [日本語](../architecture.md)

## 시스템 구성 (C4 컨테이너)

```mermaid
flowchart TB
  Student(["센슈대 학생"])
  subgraph Senfi["センピ"]
    Client["클라이언트<br/>Expo · React Native<br/>iOS · Android · 웹"]
    SW["서비스 워커<br/>웹 알림 복호화"]
    Api["API<br/>Expo Router API Routes"]
    Db[("데이터베이스<br/>PostgreSQL")]
    Cron["예약 작업<br/>pg_cron"]
  end
  GoogleApi["Google API<br/>로그인 · Classroom · Gmail · Drive"]
  Univ["대학 공개 사이트<br/>공지 · 시라바스"]
  Push["푸시 서비스<br/>Web Push · Expo Push"]
  Llm["AI API<br/>공지 요약 · 챗봇 (선택)"]
  Student --> Client
  Client -->|"개인 데이터"| GoogleApi
  Client -->|"공개 데이터 · 알림 등록"| Api
  Api --> Db
  Cron -->|"5분마다, 한 번 쓰는 토큰"| Api
  Api --> Univ
  Api --> Push
  Api -.-> Llm
  Push --> SW
  Push --> Client
  SW --> Student
```

## 데이터를 두는 곳

| 데이터 | 두는 곳 | 서버로 가는가 |
|---|---|---|
| Classroom 수업·공지·과제 | 기기 | 원문은 가지 않음. 웹 알림을 켜면 암호문만 |
| 시라바스 검색 조건(수업명·학기·요일·교시) | 서버 DB(검색 결과의 키) | 계정 정보 없이 감 |
| 포털 공지 메일(Gmail) | 기기 | 암호문으로도 가지 않음 |
| 이수 기록·시간표 편집 | 기기, 켜면 본인의 Google Drive | 가지 않음 |
| 대학 공지·시라바스 | 서버 DB | 공개 데이터 |
| 웹의 수업 알림 문구 | 서버 DB | 암호문만 |
| 챗봇 질문 | 저장하지 않음 | 답을 만들 때만 |

앱은 학교 계정의 비밀번호를 받지 않고, 로그인이 필요한 학교 사이트를 크롤링하지 않습니다.

## 웹 수업 알림의 흐름

```mermaid
sequenceDiagram
  participant B as 브라우저
  participant S as API
  participant D as DB
  participant C as pg_cron
  participant P as 푸시 서비스
  participant W as 서비스 워커
  B->>B: 시간표로 알림 문구 생성
  B->>B: 내보낼 수 없는 키로 암호화 (AES-GCM)
  B->>S: 암호문 + 보낼 시각
  S->>D: 저장
  loop 5분마다
    C->>S: 한 번 쓰는 토큰으로 호출
    S->>D: 토큰을 지우며 확인, 보낼 알림 조회
    S->>P: 암호문 그대로 발송
  end
  P->>W: 전달
  W->>W: 같은 기기의 키로 복호화해 표시
```

iOS·Android 앱은 수업 알림을 기기 안에서 예약하므로 서버에 아무것도 맡기지 않습니다.

## 데이터 모델

주요 테이블만 간추린 그림입니다.

```mermaid
erDiagram
  notices ||--o| notice_insights : "요약과 판정"
  push_subscriptions ||--o{ push_reminders : "맡긴 알림"
  push_devices ||--o{ push_tickets : "발송 결과"
  notices {
    text id PK
    text title
  }
  notice_insights {
    text notice_id PK, FK
    text summary
    text topic
    jsonb cancellations
  }
  push_subscriptions {
    uuid id PK
    text token_hash
  }
  push_reminders {
    uuid subscription_id FK
    timestamptz fire_at
    text payload
  }
  push_devices {
    uuid id PK
    text token_hash
  }
  push_tickets {
    uuid device_id FK
  }
  request_slots {
    text id PK
    timestamptz last_at
    integer day_count
  }
```

모든 테이블에 RLS를 켜고 공개 키에는 권한을 주지 않아, 서버만 DB를 읽고 씁니다.

## 코드 구조

```
src/
├── app/         라우트와 API 엔드포인트
├── screens/     화면 본체
├── components/  공용 UI
├── hooks/       상태와 데이터 받기
├── utils/       화면과 떨어진 순수 로직
├── constants/   학사력, 학과, 테마 같은 데이터
└── server/      서버 전용 (앱에서 불러오면 린트가 막음)
```

판정 로직을 `utils/`의 순수 함수로 떼어 두어, 화면 없이 테스트합니다.

## 배포

```mermaid
flowchart LR
  Merge["main에 머지"] --> Web["웹 · API 배포"]
  Web --> Preview["테스트 앱<br/>OTA 업데이트"]
  Web --> Store["스토어 앱<br/>OTA 업데이트"]
  Milestone["마일스톤 닫기"] --> Release["태그 · GitHub Release"]
```
