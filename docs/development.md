# 開発ガイド

このドキュメントはローカル開発とデプロイの手順をまとめたものです。

---

## クイックスタート

```bash
# AWS認証（バックエンド付きのローカル起動前に必要）
# 利用するアカウントのSSOプロファイルを指定する
aws sso login --profile <SSOプロファイル>

# メイン画面だけ（AWS不要）
npm run dev:ui

# 普段の機能開発（Cognito / AgentCore ローカル）
npm run dev

# 配信経路まで含めた確認
npm run dev:full
```

Git への push だけでは本番 AWS は変わりません。本番へ反映するには CDKD を明示的に実行します。Amplify Gen2 の手順は `legacy/amplify` ブランチを参照してください。

---

## ローカル開発サーバー

| 目的 | コマンド | AWS |
|---|---|---|
| メイン画面だけ | `npm run dev:ui` | 不要 |
| 認証画面だけ | `npm run dev:auth` | 不要 |
| 普段の機能開発 | `npm run dev` | Cognito、Bedrock、Secrets Manager |
| 配信経路まで | `npm run dev:full` | 本番相当の Cognito と CDKD 状態 |

- `npm run dev` は Vite（http://localhost:5173）と AgentCore ローカルを起動します
- `npm run dev:full` は CloudFront 相当の経路（http://localhost:8080）まで含めます
- AWS を使うコマンドでは `AWS_PROFILE` を指定するか、デフォルトの認証情報チェーンを使います

### 認証つきで起動するときの接続設定

`npm run dev` と `npm run dev:full` はログイン処理を通るため、リポジトリ直下に `runtime-config.local.json` が必要です。本番の `/runtime-config.json` と同じ形式にしているため、ローカルと本番でブラウザから見た経路は変わりません。Git 管理外なので、端末ごとに配置します。

```json
{
  "auth": {
    "region": "us-east-1",
    "userPoolId": "us-east-1_xxxxxxxxx",
    "userPoolClientId": "xxxxxxxxxxxxxxxxxxxxxxxxxx",
    "cognitoDomain": "pawapo-minoruonda.auth.us-east-1.amazoncognito.com"
  },
  "agent": {
    "runtimeArn": "arn:aws:bedrock-agentcore:us-east-1:<アカウント>:runtime/pawapo_agent-xxxxxxxx",
    "protocol": "HTTP"
  },
  "sharing": { "baseUrl": "https://pawapo.minoruonda.com/slides" },
  "environment": "local"
}
```

いちばん確実なのは、本番が返している内容をそのまま取得する方法です。取り違えを防ぐため、`environment` だけ `local` に書き換えます。

```bash
curl -sS https://pawapo.minoruonda.com/runtime-config.json > runtime-config.local.json
```

`cognitoDomain` を設定すると、ローカルでも Google ログインが使えます。Cognito のアプリクライアントには `http://localhost:5173/` が登録済みです。この項目を外すと Google のボタンが表示されなくなり、メールとパスワードだけになります。

ファイルが無い場合、または `auth.userPoolId` と `agent.runtimeArn` が欠けている場合、Vite は `/runtime-config.json` に対して 503 と理由を返します。

`npm run dev` は `VITE_AGENT_ENDPOINT=/local-agent` を渡すため、スライド生成は手元の AgentCore で処理されます。`agent.runtimeArn` が本番を指していても、生成のリクエストは本番へ送られません。ログインだけは本番の Cognito を通ります。専用の検証用 User Pool は移行時に廃止しました。

`npm run dev:ui` と `npm run dev:auth` はモックで動作するため、このファイルは不要です。

---

## インフラ（CDK / CDKD）

```bash
npm run infra:synth
npm run infra:diff
npm run infra:dry-run
```

テーマCSSはこれらのコマンドが `copy-themes` で配置します。手動で `cdkd` を実行するときは、先に `npm run copy-themes` を実行してください。

`cdk.json` のドメインなどの context は作者の公開アプリ向けです。自分のAWSに載せるときは書き換えてください。

---

## 環境変数

プロジェクトルートの `.env` に置きます。

```bash
VITE_USE_MOCK=false
TAVILY_API_KEYS=tvly-xxxxx,tvly-yyyyy
TEST_USER_EMAIL=test@example.com
TEST_USER_PASSWORD=TestPass123!
```

---

## KAG社内版リポジトリへの変更反映

KAG社内版は別リポジトリで運用しています。KAG社内版固有のテーマ、ドメイン、認証制限などをこの一般公開リポジトリへ混ぜないため、共通変更はマージではなく cherry-pick で反映します。

```
.
├── marp-agent/             # 一般公開版
└── marp-agent-kag/         # 社内向け別リポジトリ
```

### 反映例

```bash
# 一般公開版で作業後、KAG社内版に反映
cd ../marp-agent-kag
git cherry-pick <commit-hash>
git push origin main
```

**注意**: 公開リポジトリには、一般公開版やKAG社内版の実際の AWS アカウント ID、User Pool ID、証明書 ARN、Role ARN などの具体値は書かないでください。KAG社内版の運用方針や反映手順は記載できます。

---

## 本番デプロイ

GitHub へ push しても本番 AWS は変わりません。差分確認と dry-run を行い、スタックを明示的に指定してから CDKD を実行します。

複数セッションで作業している場合は、push 前に `git log --oneline origin/main..HEAD` で送信対象を確認してください。今回の作業と無関係なコミットが含まれていれば push しないでください。

旧 Amplify Gen2 の自己ホストと `[skip-cd]` は `legacy/amplify` ブランチの手順です。

---

## トラブルシューティング

### Runtime重複エラー

```
Resource of type 'AWS::BedrockAgentCore::Runtime' with identifier 'xxx' already exists.
```

```bash
aws bedrock-agentcore-control list-agent-runtimes --region us-east-1
aws bedrock-agentcore-control delete-agent-runtime --agent-runtime-id {runtimeId} --region us-east-1
```

Amplify sandbox の起動・削除は `legacy/amplify` ブランチを使います。

---

## 関連ドキュメント

- `docs/new-architecture.html`：新基盤の構成
- `docs/knowledge/`：技術的な知見・調査結果
- `docs/spec.md`：機能仕様
- `docs/todo.md`：タスク管理
