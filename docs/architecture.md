# 設計資料

[← README](../README.md) · [한국어](ko/architecture.md)

## システム構成（C4 コンテナ図）

```mermaid
flowchart TB
  Student(["専修大学の学生"])
  subgraph Senfi["センピ"]
    Client["クライアント<br/>Expo · React Native<br/>iOS · Android · Web"]
    SW["Service Worker<br/>Web 通知の復号"]
    Api["API<br/>Expo Router API Routes"]
    Db[("データベース<br/>PostgreSQL")]
    Cron["定期ジョブ<br/>pg_cron"]
  end
  GoogleApi["Google API<br/>ログイン · Classroom · Gmail · Drive"]
  Univ["大学の公開サイト<br/>お知らせ · シラバス"]
  Push["プッシュサービス<br/>Web Push · Expo Push"]
  Llm["AI API<br/>お知らせの要約 · チャット（任意）"]
  Student --> Client
  Client -->|"個人データ"| GoogleApi
  Client -->|"公開データ · 通知の登録"| Api
  Api --> Db
  Cron -->|"5分ごと、使い捨てトークン"| Api
  Api --> Univ
  Api --> Push
  Api -.-> Llm
  Push --> SW
  Push --> Client
  SW --> Student
```

## データの保存先

| データ | 保存先 | サーバーに送るか |
|---|---|---|
| Classroom の授業・お知らせ・課題 | 端末 | 原文は送らない。Web 通知を有効にした場合は暗号文のみ |
| シラバスの検索条件（授業名・学期・曜日・時限） | サーバーの DB（検索結果のキー） | アカウント情報を付けずに送る |
| ポータルのお知らせメール（Gmail） | 端末 | 暗号文でも送らない |
| 履修記録・時間割の編集 | 端末。有効にすると本人の Google Drive | 送らない |
| 大学のお知らせ・シラバス | サーバーの DB | 公開データ |
| Web の授業通知の文面 | サーバーの DB | 暗号文のみ |
| チャットの質問 | 保存しない | 回答を作るときだけ |

アプリは大学アカウントのパスワードを受け取らず、ログインが必要な大学サイトのクローリングも行いません。

## Web の授業通知の流れ

```mermaid
sequenceDiagram
  participant B as ブラウザ
  participant S as API
  participant D as DB
  participant C as pg_cron
  participant P as プッシュサービス
  participant W as Service Worker
  B->>B: 時間割から通知の文面を作成
  B->>B: 取り出せない鍵で暗号化 (AES-GCM)
  B->>S: 暗号文 + 送信時刻
  S->>D: 保存
  loop 5分ごと
    C->>S: 使い捨てトークンで呼び出し
    S->>D: トークンを消しながら確認、送る通知を取得
    S->>P: 暗号文のまま送信
  end
  P->>W: 配信
  W->>W: 同じ端末の鍵で復号して表示
```

iOS・Android アプリは授業の通知を端末内で予約するため、サーバーには何も預けません。

## データモデル

主なテーブルだけを抜き出した図です。

```mermaid
erDiagram
  notices ||--o| notice_insights : "要約と判定"
  push_subscriptions ||--o{ push_reminders : "預けた通知"
  push_devices ||--o{ push_tickets : "送信結果"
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

すべてのテーブルで RLS を有効にし、公開キーには権限を与えていないため、DB を読み書きできるのはサーバーだけです。

## コードの構成

```
src/
├── app/         ルートと API エンドポイント
├── screens/     画面の本体
├── components/  共通 UI
├── hooks/       状態管理とデータ取得
├── utils/       画面から切り離した純粋なロジック
├── constants/   学事暦、学科、テーマなどのデータ
└── server/      サーバー専用（アプリから読み込むと lint エラー）
```

判定ロジックは `utils/` の純粋関数に切り出し、画面なしでテストしています。

## デプロイ

```mermaid
flowchart LR
  Merge["main にマージ"] --> Web["Web · API をデプロイ"]
  Web --> Preview["テスト用アプリ<br/>OTA 更新"]
  Web --> Store["ストア版アプリ<br/>OTA 更新"]
  Milestone["マイルストーンを閉じる"] --> Release["タグ · GitHub Release"]
```
