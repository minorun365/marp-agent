# セットアップ・ライブラリ

## 使用ライブラリ・SDK

方針として、すべて最新版を使用する。

### フロントエンド
- React
- TypeScript
- Vite
- Tailwind CSS v4（ゼロコンフィグ、@theme でカスタムカラーを定義）
- Vitest + React Testing Library（テスト）

### AWS
- aws-amplify（ブラウザの Cognito Auth クライアント）

### エージェント・インフラ
- strands-agents[openai,otel]>=1.47.0（Python >=3.13、Mantle Responses APIとOTELに対応）
- strands-agents-tools>=0.1.0（ビルトインツール群）
- bedrock-agentcore>=1.2.0（AgentCore SDK）
- botocore[crt]>=1.42.34（AWS CLI login認証用）
- tavily-python>=0.5.0（Web検索API）
- pdfplumber>=0.11.0（PDFのテキスト抽出、参考資料のアップロード用）
- @marp-team/marp-cli
- @aws-cdk/aws-bedrock-agentcore-alpha

---

## Python環境管理（uv）

### 概要
- Rustで書かれた高速なPythonパッケージマネージャー
- pip/venv/pyenvの代替

### 基本コマンド
```bash
# プロジェクト初期化
uv init --no-workspace

# 依存追加
uv add strands-agents bedrock-agentcore

# スクリプト実行
uv run python script.py
```

### AWS CRT を使う場合
```bash
uv add 'botocore[crt]'
```
