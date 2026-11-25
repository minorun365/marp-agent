# AGENTS.md

This file provides guidance to coding agents (Claude Code / Codex) when working with code in this repository.

## プロジェクト概要

「パワポ作るマン」は、AIがMarp形式でスライドを自動生成するWebアプリで、**2026-11-19 に提供を終了した**。本番では案内ページと共有スライドだけを配っており、手で変えた内容と CDKD の状態とのずれは `docs/deploy.md` の「提供終了」節にある。CloudFront から画面を配信し、ブラウザが Amazon Bedrock AgentCore Runtime へ直接つながる。インフラは AWS CDK を CDKD でデプロイする。

## 開発コマンド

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

# 認証スキップでUIのみ確認
npm run dev:ui

# リント
npm run lint

# ビルド
npm run build

# テスト（フロントエンド）
npm run test

# テスト（バックエンド）
python -m pytest tests/

# インフラ
npm run infra:synth
npm run infra:diff
npm run infra:dry-run
```

## アーキテクチャ

```
[ブラウザ] ←→ [React + Tailwind] ←SSE→ [AgentCore Runtime]
                                              │
                                              ├── Strands Agent (Python)
                                              ├── Grok 4.6（標準。Bedrock Mantle / us-west-2）
                                              │   Sonnet 4.6は停止中の表示でUIに残す。Kimi K2.5 / GPT-5.6 Sol / GLM-5等は設定保持・無効化中
                                              └── Marp CLI (PDF/PPTX/編集可能PPTX変換)
```

### ディレクトリ構成

| パス | 内容 |
|------|------|
| `src/` | Reactフロントエンド |
| `src/hooks/api/` | API呼び出し（agentCoreClient, exportClient） |
| `src/hooks/streaming/` | SSE処理（sseParser） |
| `src/hooks/mock/` | モックモード用（mockClient） |
| `src/components/Chat/` | チャットUI（index, ChatInput, ChatInput.test, MessageList, MessageBubble, StatusMessage, constants, types） |
| `src/components/Chat/hooks/` | Chat専用フック（useChatMessages, useStreamingText, useTipRotation） |
| `src/components/` | その他UIコンポーネント（SlidePreview, ShareConfirmModal, ShareResultModal） |
| `infra/` | CDK アプリ（Foundation / Auth / Agent / Web） |
| `infra/lambda/auth/` | 認証まわりの Lambda（user-migration, google-link, google-idp-manager, legacy-pools） |
| `infra/web/` | React を配信する Lambda（Lambda Web Adapter） |
| `agent/` | Pythonエージェント本体。AgentCore Runtime のコンテナはこのフォルダから作る |
| `agent/tools/` | ツール定義（output_slide, web_search, generate_tweet_url, http_request） |
| `agent/exports/` | PDF/PPTX変換（slide_exporter） |
| `agent/session/` | セッション管理（manager） |
| `agent/sharing/` | 共有機能（s3_uploader） |
| `docs/knowledge/` | 詳細なナレッジベース（下記参照） |

### スライド生成で使える表現の範囲

現行のエージェントには図を生成するツールがないため、プロンプト調整で「図解を作る」「図へ組み替える」と指示しない。使えるのはMarp Markdownで表現できる通常文、箇条書き、表、引用・定義、コードと、ユーザーが渡した既存画像である。図の生成手段を実装するまでは、見せ方の多様性を図で補わせない。

### 主要な技術スタック

- フロントエンド: React 19 + Vite + Tailwind CSS v4
- バックエンド: Bedrock AgentCore + Strands Agents (Python)
- 認証: Cognito User Pools（ブラウザは Amplify Auth クライアント）
- IaC: AWS CDK + CDKD
- Web配信: CloudFront + Lambda Web Adapter

## ナレッジベース

詳細な技術情報は `docs/knowledge/` に分けてまとめている。トラブルシューティングや実装パターンはこちらを参照する。

| ファイル | 内容 |
|----------|------|
| [setup.md](docs/knowledge/setup.md) | 使用ライブラリ、Python環境管理（uv） |
| [backend.md](docs/knowledge/backend.md) | AgentCore SDK、Strands Agents、セッション管理、Observability |
| [cdk.md](docs/knowledge/cdk.md) | AgentCore CDK。現行の CDKD と Amplify 時代の Hotswap 知見 |
| [marp.md](docs/knowledge/marp.md) | Marp CLI、テーマ、Marp Core |
| [frontend.md](docs/knowledge/frontend.md) | React、Tailwind CSS、フロントエンド構成 |
| [amplify.md](docs/knowledge/amplify.md) | Amplify Gen2 時代の Cognito・ビルド知見（現行本番の手順ではない） |
| [features.md](docs/knowledge/features.md) | API接続、シェア機能、共有機能、ローカル開発 |
| [temp-improvement.md](docs/temp/temp-improvement.md) | セッション単価改善（分析・施策・効果測定） |

## CloudWatch Logs 調査

CloudWatch Logs を調査するときは、以下の優先順位で手段を選ぶ。

### 1. CloudWatch MCP サーバー（推奨）

`awslabs-cloudwatch-mcp-server` の MCP ツールを使う。`mcp__awslabs-cloudwatch-mcp-server__*` で自動承認されている。
- `describe_log_groups` → `execute_log_insights_query` → `get_logs_insight_query_results` の流れで調査する
- ログ調査をサブエージェントに委任する場合は `app-test-debug-agent` や `general-purpose` など MCP アクセス可能なエージェントを使う

### 2. Bash フォールバック（MCP が disconnected の場合）

MCP サーバーが利用できない場合のみ、Bash で `aws logs` コマンドを使う。その際は以下のルールを必ず守る。

- コマンドは必ず `aws` で始め、先頭にコメント `#` や `sleep` を付けない
- 1つの Bash 呼び出しで実行する aws コマンドは1つとし、複数コマンドを `&&` や改行で繋げない
- 理由: 自動承認パターン `Bash(aws:*)` は先頭が `aws` で始まる単一行コマンドにだけマッチし、複数行コマンドやコメント付きコマンドは手動承認になる

## デプロイ先情報の取り扱い

- このリポジトリが公開されていることと、本番環境のAWSアカウント所有者は別の情報として扱う。
- ローカル開発用のAWS profile名や残存する旧リソースから、現行の本番デプロイ先を推測しない。
- 本番環境を調査するときは、Git追跡対象外の運用設定を使い、リポジトリURL・ブランチ・現行Runtimeを照合して対象を特定する。
- AWSアカウントID、profile対応表、組織名とデプロイ先の関係、実リソースIDは、公開ファイル・コミットメッセージ・リリースノートへ記載しない。
- これらの対応表を含む運用スキルはローカル専用とし、Gitへ追加しない。

- 本番へは `npm run infra:deploy` や素の `cdkd` を直接使わず、`deploy-prod` スキル（ローカル専用）のラッパー経由で出す。`main` への push だけでは本番は変わらない。
- デプロイの完了条件は、構成を確認する `npm run prod:verify` と経路を確認する `npm run prod:smoke` の両方が通ることである。成功表示ではなく終了コードで判定する。
- 細則として、作業ブランチからの巻き戻り、テーマCSSの配り方、ECRトークン切れ、完了条件の背景、「生成が遅い」ときの調べ方が `docs/deploy.md` の「本番デプロイの運用」にある。デプロイ・本番調査・速度の調査の前に読む。

## E2Eテスト手順

コード変更後のE2Eテストは、ログイン済みのブラウザでローカルURLを開いて確認する。

### 手順

1. `aws sts get-caller-identity` でAWSセッションを確認する
2. 目的に合わせて `npm run dev:ui` / `npm run dev` / `npm run dev:full` で起動する
3. ブラウザで確認する
   - ログインページの表示を確認する
   - `.env` の TEST_USER_EMAIL/TEST_USER_PASSWORD を使ってテスト用ユーザーでログインする
   - モデルセレクターの表示と選択肢を確認する
   - 必要に応じてスライド生成の動作を確認する
4. テスト完了後、起動したプロセスを停止する

## Git コミットルール

- コミットメッセージは1行のシンプルな日本語で書く
- `Co-Authored-By: Claude` や `Co-Authored-By: Codex` などのAI協働の痕跡は入れない

## 公開リポジトリに書かないもの

実際の AWS アカウントID、User Pool ID、証明書ARN、IAM Role ARN などの具体値を書かない。

## リリース管理（セマンティックバージョニング）

mainブランチへ機能追加をデプロイしたあと、リリースを作成する。

### バージョン番号の決め方

| 種類 | 例 | 用途 |
|------|-----|------|
| メジャー | v1.0.0 → v2.0.0 | 破壊的変更 |
| マイナー | v1.0.0 → v1.1.0 | 新機能追加 |
| パッチ | v1.0.0 → v1.0.1 | バグ修正 |

### リリース作成手順

1. `git log <前回タグ>..HEAD --oneline` で前回リリースからの全コミットを確認する
2. コミット内容を分類してリリースノート本文を作成する
3. `--generate-notes` は使わず、`--notes` オプションで本文を指定してリリースを作成する

```bash
gh release create vX.Y.Z --title "vX.Y.Z 変更内容の要約" --notes "$(cat <<'EOF'
## 新機能
- 機能の説明

## 改善
- 改善の説明

## バグ修正
- 修正の説明

**Full Changelog**: https://github.com/minorun365/marp-agent/compare/v前回...vX.Y.Z
EOF
)"
```

### リリースノートのルール

- `--generate-notes` は中身スカスカになるため使わず、必ず手書きする
- シンプルに保つため、絵文字は使わない
- 「新機能」「改善」「バグ修正」のカテゴリに分類する
- 各項目はコミットメッセージのコピペではなく、ユーザー視点で具体的に何が変わったかを書く

### リリース対象外

- ドキュメントのみの変更
- CI/CD・開発環境の設定変更
- KAG社内版リポジトリ（このリポジトリではリリースを作成しない）

- README には機能紹介・インストール・使い方だけを載せる。挙動の細部・設定項目・運用の注意を足したくなったら `docs/` の該当ページへ書き、README からはリンクだけ張る。
