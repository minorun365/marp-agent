# パワポ作るマン（marp-agent）実装計画

## 概要

MarpでスライドをAI生成するWebアプリケーション。非エンジニアでもブラウザから指示を出して、スライドの作成・編集・プレビュー・PDFダウンロードができる。

## 主要機能

| 機能 | 説明 |
|------|------|
| スライド生成 | チャットで指示するとMarp形式のスライドを自動生成 |
| スライド修正 | 生成済みスライドに対して「ここを直して」と編集指示 |
| 会話履歴保持 | セッション内で会話を継続（コンテキスト維持） |
| リアルタイムプレビュー | ブラウザ上でスライドを即座に確認 |
| PDFダウンロード | 日本語対応のPDFを生成・ダウンロード |
| Web検索 | Tavilyで最新情報を調べてスライドに反映 |
| Xシェア | PDFダウンロード後にツイートURLを自動生成 |
| モデル選択 | Kimi K2.5を標準モデルとして試験運用。Sonnet 4.6は停止理由を表示して選択不可 |

## 命名規則

| 用途 | 名称 |
|------|------|
| アプリ名（表示用） | パワポ作るマン |
| リポジトリ名 | marp-agent |
| リソース名（AWS） | marp-agent / marp |

## アーキテクチャ

<img width="1362" height="759" alt="アーキテクチャ図" src="https://github.com/user-attachments/assets/21c580e9-6c09-4ef8-ba82-90014522871b" />

## 技術スタック

| レイヤー | 技術 |
|---------|------|
| フロントエンド | React + TypeScript (Vite) + Tailwind CSS v4 |
| 認証UI | アプリ内 Auth 画面（Amplify Auth クライアント） |
| AIエージェント | Strands Agents (Python) |
| LLM | Bedrock Kimi K2.5（試験運用中の標準）。Sonnet 4.6とMantle GPT-5.6 Solは設定保持・無効 |
| スライド変換 | Marp Core（プレビュー）/ Marp CLI（PDF生成） |
| 認証 | Cognito User Pools |
| インフラ | AWS CDK + CDKD |
| Web配信 | CloudFront + Lambda Web Adapter |
| ランタイム | Bedrock AgentCore |
| Observability | OpenTelemetry (ADOT) → CloudWatch |

## 環境分岐

| 環境 | ビルド方式 |
|------|-----------|
| ローカル | `npm run dev` / `npm run copy-themes` + CDKD local |
| 本番 | CDKD がコンテナイメージをビルドして AgentCore / Web に載せる |

Amplify Console の `deploy-time-build` は Gen2 時代の手段。自己ホストは [`legacy/amplify`](https://github.com/minorun365/marp-agent/tree/legacy/amplify)。

## タスク管理

→ [TODO.md](./TODO.md) を参照

## 解決済みの問題

| 問題 | 解決策 |
|------|--------|
| Docker Hubレート制限（429エラー） | ECR Public Gallery使用（`public.ecr.aws/docker/library/python:...`） |
| Amplify ConsoleにDockerがない | カスタムビルドイメージ設定（旧）。現行は CDKD |

## ディレクトリ構成

```
marp-agent/
├── docs/                        # ドキュメント
├── infra/                       # 現行の CDK（Foundation / Auth / Agent / Web）
├── agent/                       # Python エージェント本体（AgentCore Runtime のコンテナ）
├── src/                         # React フロントエンド
└── package.json
```

## 決定済み事項

| 項目 | 決定 |
|------|------|
| 認証 | 本番のみCognito認証 |
| テーマ | borderテーマ（コミュニティテーマ） |
| モデル | Kimi K2.5のみ有効。Sonnet 4.6は停止理由を表示して選択不可。GPT-5.6 Sol、Sonnet 5、GLM-5、Opus 4.6も設定保持・無効 |
| リージョン | 本番は us-east-1。Amplify 時代はバージニア / オレゴン / 東京も可だった |

## 参考リンク

- [Marp公式](https://marp.app/)
- [Strands Agents](https://github.com/strands-agents/strands-agents)
- [CDKD](https://github.com/go-to-k/cdkd)
- [Bedrock AgentCore](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-agentcore.html)
- [deploy-time-build](https://github.com/tmokmss/deploy-time-build)
