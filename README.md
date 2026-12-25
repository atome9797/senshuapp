![センピ](images/cover.png)

# センピ (Senfi) · 専大生のための時間割アプリ

**日本語** | [한국어](README.ko.md)

Google Classroom、学内ポータルからのお知らせメール、大学ホームページ、シラバスに散らばった情報を、**ひとつの時間割**にまとめるアプリです。React Native（Expo）の単一コードで iOS・Android・Web に対応し、企画からデザイン、開発、ストア公開までを一人で担当しました。

- iOS: [App Store](https://apps.apple.com/app/id6848097447)（2026年12月18日公開）
- Web: [アプリを開く](https://senshu-app.expo.app) · [アプリ紹介](https://senshu-app.expo.app/about)
- Android: Google Play でクローズドテスト中

> 学生が個人で開発した非公式アプリであり、専修大学とは関係ありません。
> このリポジトリはポートフォリオ用の紹介資料です。アプリのソースコードは非公開リポジトリで管理しています。

## 画面

| 時間割 | 授業のお知らせ | カレンダー |
|:---:|:---:|:---:|
| <img src="images/timetable.png" width="240" alt="休講・補講・教室変更を表示した週間時間割"> | <img src="images/notices.png" width="240" alt="Classroom とポータルのお知らせ一覧"> | <img src="images/calendar.png" width="240" alt="課題の締切と休暇を表示したカレンダー"> |

| 授業の詳細 | 学科・卒業要件 |
|:---:|:---:|
| <img src="images/course.png" width="240" alt="各回の日程と講義計画"> | <img src="images/curriculum.png" width="240" alt="学科ごとの卒業要件と単位"> |

画面の授業・お知らせ・教員名は、デモ用の架空データです。

## 開発の背景

授業の資料や課題は Google Classroom、休講や教室変更は学内ポータル、講義計画はシラバスにあります。今日の授業を確かめるだけでも、複数のサイトを行き来する必要がありました。

Classroom の授業情報に曜日と時限が書かれていることに着目し、ログインするだけで時間割ができ、その上に変更点が表示される仕組みにしました。

## 主な機能

- **時間割の自動作成**: Classroom の授業から時間割を作り、連続する時限と教員名は公開シラバスで補います。
- **休講・補講・教室変更**: お知らせの文章から日付と時限を読み取り、該当するコマに表示します。
- **課題と試験**: 締切が近い未提出の課題を時間割の上にまとめ、カレンダーにも表示します。
- **通知**: 休講、締切、今日の授業、大学のお知らせを通知します。
- **履修記録**: 学科ごとの卒業要件と修得単位を確認できます。
- **案内チャット**: 登録済みの学内案内から、質問に合う答えを探します。
- **着せかえ**: テーマ、フォント、文字色、写真・動画の背景、ダークモードを選べます。

## 技術スタック

| 領域 | 使用技術 |
|---|---|
| アプリ・Web | TypeScript 6, React 19, React Native 0.88, Expo SDK 58, Expo Router, Reanimated |
| サーバー | Expo Router API Routes, EAS Hosting（Cloudflare Workers） |
| データ | Supabase PostgreSQL, RLS, pg_cron, pgvector |
| 外部連携 | Google Identity, Classroom・Gmail・Drive API, Web Push, Expo Push |
| AI | Claude API（構造化出力）, OpenAI Embeddings。API キーの設定で有効になるオプション機能 |
| 品質・配信 | Jest, ESLint, EAS Build・Update・Workflows, GitHub Actions |

## 構成

```mermaid
flowchart LR
  subgraph Device["学生の端末"]
    App["センピ<br/>iOS · Android · Web"]
    Local[("端末内の保存領域<br/>時間割 · お知らせ · 記録")]
  end
  subgraph Google["Google"]
    GApi["Classroom · Gmail · Drive"]
  end
  subgraph Server["サーバー"]
    Api["API Routes<br/>EAS Hosting"]
    Db[("PostgreSQL<br/>Supabase")]
  end
  Univ["大学ホームページ<br/>公開シラバス"]
  App <-->|"学生の権限で直接"| GApi
  App <--> Local
  App <-->|"公開データ · 通知の登録"| Api
  Api <--> Db
  Api -->|"間隔と1日の上限を守って要求"| Univ
```

設計の要は、**個人情報と公開情報の経路を分けたこと**です。お知らせ・課題・メールは端末が Google から直接受け取ります。サーバーに送るのは、シラバス検索に使う授業名・曜日・時限や、Web 通知を有効にしたときの暗号文など、必要なものに限ります。詳しい図は[設計資料](docs/architecture.md)にあります。

## 解決した課題

| 課題 | 解決策 |
|---|---|
| サーバーが授業の内容を知らないまま Web 通知を送る必要がある | 端末で暗号化した文面と送信時刻だけをサーバーに預け、受け取った端末で復号 |
| 利用者が増えると大学サーバーの負荷も増える | 取得結果を共有し、要求の間隔と1日の上限を DB の行ロックでサーバー全体として管理 |
| お知らせは人が書いた自由な文章である | 日付と時限を読み取り、条件・否定・質問は除外。必ず原文を開けるようにした |
| Gmail の権限ひとつで、登録者全員に警告画面が出る | 登録時は警告の出ない権限だけを求め、Gmail は使いたい人にだけ個別に依頼 |

検討の過程と選択の代償は[技術的な判断](docs/decisions.md)にまとめました。

## 数字で見る

2026年12月26日時点です。

| 項目 | 値 |
|---|---|
| 最初の PR から App Store 公開まで | 11日（12/8 → 12/18） |
| マージした PR | 102件 |
| クローズした Issue | 80件 |
| 自動テスト | 1,825件（116ファイル） |
| TypeScript コード | 約5万行（テストを除き、データファイルを含む） |

## 詳しい資料

- [設計](docs/architecture.md): システム構成、通知の流れ、データモデル
- [技術的な判断](docs/decisions.md): 課題、選択、トレードオフ

## 作者

KIM YOUNGHOON · [GitHub @atome9797](https://github.com/atome9797)

© 2026 KIM YOUNGHOON. このリポジトリの文章と画像の無断転載を禁じます。
