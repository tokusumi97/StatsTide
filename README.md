**日本語** | [English](README.en.md)

# StatsTide

グラフや統計データを見せ合い、匿名で気軽に語り合えるチャットサービスです。

**[https://app.statstide.com](https://app.statstide.com)**（登録不要・日本語／英語対応）

<img src="readme-images/home.ja.png" alt="StatsTideのホーム画面。ルームのグラフと投稿、AIによる要約が並んでいる" width="560">

企画からリリース・保守まで、個人で行っているプロジェクトです。開発・本番環境の構築と設定、ライブラリの選定は管理人が行い、コードはClaude Codeで生成しています。

## 1. 概要

StatsTideは、グラフや統計データを起点に会話が生まれる場を目指したWebサービスです。テーマごとの「ルーム」にグラフを投稿し、気づいたことや疑問を自由に話し合えます。

2026年8月に開発を始め、同年12月31日に一般公開しました。公開後の運用・保守も続けています。

## 2. 主要機能

### チャット

テーマごとのルームに、文章とグラフの画像を投稿できます。気になる投稿には、スレッドで返信できます。会員登録は不要です。画面は日本語と英語に対応しています（投稿の本文は翻訳されません）。

### AIによる自動生成

- **要約と提案**：ルームの投稿をAIが定期的に要約し、次の投稿のヒントも示します。途中から参加しても、話の流れをつかめます。
- **バブルマップ**：ルームの話題を、盛り上がりに応じた大きさの泡で表します。何が話されているかをひと目で見渡せます。

<img src="readme-images/ai-summary.ja.png" alt="AIが作成した要約。概要、盛り上がっている話題、次の投稿の提案が並んでいる" width="384">

<img src="readme-images/ai-insights.ja.png" alt="AIが作成したバブルマップ。中央の話題のまわりに、関連する話題が泡で並んでいる" width="560">

### リクエスト

新しいルームや機能の要望、不具合の報告を匿名で送れます。公開された要望には対応の状況と回答が表示され、「GOOD」で共感を伝えられます。

<img src="readme-images/request.ja.png" alt="リクエストの画面。新規ルーム要請、機能要望、障害報告、その他の4つから選んで送る" width="533">

## 3. システム構成図

```mermaid
flowchart LR
    User["利用者の<br/>ブラウザ"]
    Blob[("画像<br>Blob Storage")]
    API["API<br>Azure Functions"]
    Monitor["Application Insights"]
    DB[("データベース<br>Cosmos DB")]
    Job["AI要約の<br/>定期処理<br>Azure Functions"]
    AI["Azure OpenAI"]
    Web["Webアプリ<br>Next.js / Static Web Apps"]
    Entra["Microsoft Entra ID"]

    User -->|画像の送信| Blob
    User -->|閲覧・投稿| API
    User -->|画面| Web
    API --> Blob
    API --> DB
    API -.-> Monitor
    Job -.-> Monitor
    Job --> DB
    Job --> AI
    Web -->|管理者の操作| API
    Web -.->|管理者の認証| Entra
```

- 画面、API、AIの定期処理を分け、それぞれ独立してデプロイできるようにしています。
- 画像はAPIを経由せず、APIが発行した期限付きのURLを使って、ブラウザからストレージへ直接送ります。
- AIの処理は外部に公開せず、結果だけをデータベースとAPIを通して画面に表示します。

## 4. 使用技術

| 分類 | 技術 |
|---|---|
| フロントエンド | Next.js 16（App Router）、React 19、TypeScript、Tailwind CSS 4 |
| バックエンド | Azure Functions（Node.js 22、TypeScript）、Mongoose、Zod |
| データ | Azure Cosmos DB for MongoDB、Azure Blob Storage |
| AI | Azure OpenAI |
| 認証（管理者） | Microsoft Entra ID（OpenID Connect） |
| インフラ・CI/CD | Azure Static Web Apps、Bicep、GitHub Actions、Cloudflare（DNS） |
| 監視 | Application Insights、Azure Monitor |
| テスト | Vitest、Playwright |
| 開発環境 | Claude Code、Claude Design、Dev Container、Docker、pnpm workspace |

## 5. 設計方針と技術選定の背景

### AI駆動開発（バイブコーディング）の活用

アプリケーションコードのほぼすべてをClaude Codeで生成し、機能追加や不具合修正もAIが継続して対応できる環境を整えました。基本設計、インフラ構成の検討、開発コンテナの構築、初回デプロイなど、AIだけでは難しい工程は管理人が主体となって行いました。

### クラウドネイティブアーキテクチャの採用

Microsoft Azureのマネージドサービスを中心に構成しています。フロントエンドはAzure Static Web Apps、バックエンドはAzure Functions、データベースはAzure Cosmos DBと役割を分け、インフラ管理の負荷を抑えながら、保守しやすい構成にしました。

### Azure OpenAIを活用したチャット要約機能

投稿を定期的に要約する機能を、チャットの基本機能から独立したバッチ処理として実装しました。メインのリクエスト処理と分けることで、要約の負荷や障害がチャットに影響しにくい設計です。

### Claude Designを活用したUI/UX設計

デザイン案を画面で確かめながらUIを設計し、共通のデザインシステムで画面間の一貫性を保っています。AIによるデザインの生成とレビューを開発に組み込み、効率化と品質の統一を図りました。

### IaC（Infrastructure as Code）による環境構築

Azureの主な構成はBicepで管理し、開発用と本番を同じテンプレートから作ります。本番には、開発用へのデプロイに成功したコミットだけを配置します。

### 個人情報をできるだけ持たない

会員登録を設けず、共有の仮アカウントを自動で割り当てます。氏名やメールアドレスを集めないことで、漏えいのリスクを減らしました。

## 6. セキュリティ

- **利用者**：ログインは不要です。氏名やメールアドレスの登録を求めません。
- **管理者機能**：Microsoft Entra IDと多要素認証で保護し、画面側だけでなくAPIでも認可を確かめます。アプリはパスワードを保存しません。
- **画像**：送信には、1ファイルの作成だけを許可する期限付きのURLを使います。サーバーで形式とサイズを確かめ、写真の位置情報は送信前にブラウザで取り除きます（GIFを除く）。
- **投稿**：サーバーで入力を検証し、短時間の連続投稿を制限しています。
- **AI**：投稿の本文を、AIへの指示ではなく分析対象のデータとして渡し、出力の形式も検証します。投稿者の情報はAIに渡しません。
- **環境の分離**：開発用と本番で、データと認証情報を分けています。

## ライセンス

本リポジトリは、StatsTideのプロジェクト概要および技術情報を公開するためのものです。アプリケーションのソースコードは含まれていません。

- 利用しているオープンソースソフトウェア：[オープンソースライセンス](https://app.statstide.com/licenses)
- サービスの利用条件・著作権：[利用規約](https://app.statstide.com/terms)
- 画面の画像に写っているグラフの出典：厚労省HP https://www.mhlw.go.jp/stf/newpage_21481.html
