# パワポ作るマン　by みのるん

> **パワポ作るマンは2026年11月19日で提供を終了しました。** ご利用ありがとうございました。
> スライド作りは [みのるんエージェント](https://agent.minoruonda.com/) で続けられます。共有済みのスライドのURLは引き続き開けます。
> このリポジトリはコードの参考として残しています。

[pawapo.minoruonda.com](https://pawapo.minoruonda.com/)

<p align="center">
    <img src="docs/images/pawapo1.png" alt="スライド生成中のチャット画面" width="38%" style="display:inline-block;" />
    <img src="docs/images/pawapo2.png" alt="生成したスライドのプレビュー画面" width="60%" style="display:inline-block;" />
</p>


## できること

- 作りたい内容を伝えると、AIがMarp形式のスライドを作成します
- テーマは4種類（beam / border / gradient / speee）から選べます
- 生成しながら文字のはみ出しをチェックし、あふれたスライドを自動で作り直します
- PDF・PPTX・編集可能なPPTXで書き出せます
- 共有URLを発行して、スライドをそのまま人に見せられます
- 必要に応じてWeb検索し、内容を裏取りしたうえで書きます
- できあがったスライドを紹介するX（旧Twitter）の投稿文を作れます


## アーキテクチャ

公開中のアプリは、CloudFront から画面を配信し、ブラウザから Amazon Bedrock AgentCore Runtime に直接つながる構成です。標準モデルには Grok 4.6（Bedrock Mantle 経由）を使っており、維持費の中心は Bedrock の推論料金です。インフラは AWS CDK を CDKD でデプロイします。

構成の解説は [新基盤のアーキテクチャ](docs/new-architecture.html) にあります。

Amplify Gen2 の自己ホスト手順は [`legacy/amplify`](https://github.com/minorun365/marp-agent/tree/legacy/amplify) ブランチに残しています。

<img alt="アーキテクチャ図" src="docs/images/architecture.png" />

## デプロイ手順

自分のAWS環境にデプロイする場合の手順です。このリポジトリのデフォルト設定は作者の公開アプリ向けなので、ドメインなどの CDK context は自分の環境に合わせてください。

### 前提条件

- MacBookなどのARMアーキテクチャのPC
- Node.js 20.19以上（Vite 7 の要求バージョン）
- 起動した状態の Docker Desktop
- AWSアカウント（リージョンはバージニア北部 `us-east-1`）
  - Bedrockプレイグラウンドから、利用するモデルのユースケース送信をしておく
- 自分で管理しているドメイン（CloudFront の配信用）
- Web検索機能に必要な [Tavily](https://tavily.com/) APIキー（無料）

### 1. セットアップ

```bash
git clone https://github.com/minorun365/marp-agent.git
cd marp-agent
npm install
```

### 2. CDK context を自分の環境に合わせる

`cdk.json` の `context` にある `appDomain` を、アプリを公開する自分のドメインに書き換えます。新規構築で必須なのはこの1つで、予算アラートやGoogleログインなどの任意項目は [デプロイの詳細](docs/deploy.md) にまとめています。

### 3. デプロイ

```bash
npm run infra:bootstrap   # そのAWSアカウントで初回のみ
npm run infra:synth
npm run infra:diff
npm run infra:dry-run
npm run infra:deploy
```

`infra:diff` で、触っていないスタックが `No changes` のままか確認してから `infra:deploy` を実行してください。

デプロイ後、レジストラ側のネームサーバーを作成されたホストゾーンに向けると、証明書が発行されます。詳しくは [デプロイの詳細](docs/deploy.md) を参照してください。

### 4. APIキーを入れる

シークレットの入れ物は `PawapoFoundation` が作るので、デプロイ後に値を入れます。

```bash
aws secretsmanager put-secret-value --secret-id pawapo/tavily-api-keys --secret-string 'tvly-xxxxx,tvly-yyyyy'
```

カンマ区切りで複数のキーを指定すると、レートリミット時に自動でフォールバックします。

Googleログインを使う場合は、クライアントシークレットも入れます。

```bash
aws secretsmanager put-secret-value --secret-id pawapo/google-oauth-client-secret --secret-string 'GOCSPX-xxxxx'
```

## ローカル開発

```bash
aws sso login --profile <SSOプロファイル>
npm run dev:ui     # メイン画面だけ（AWS不要、モックで動きます）
npm run dev        # Cognito と AgentCore ローカル
npm run dev:full   # CloudFront 相当の配信経路まで含めた確認
```

ローカルのエージェントは、環境変数の `TAVILY_API_KEYS` があればそちらを優先して使います。プロジェクトルートに `.env` を置いてください。

```
TAVILY_API_KEYS=tvly-xxxxx,tvly-yyyyy
```

Amplify Console で動かしたい場合は `legacy/amplify` ブランチを使います。

## 参考ブログ

- [アンチAI生成派の私が、パワポ作成AIを作った理由 - Findy Media](https://findy-code.io/media/articles/aisaji-minorun365)
- [Amplify & AgentCoreのAIエージェントをAWS CDKでデプロイしよう！ - Qiita](https://qiita.com/minorun365/items/0b4a980f2f4bb073a9e0)（Amplify Gen2 時代の記事です）
