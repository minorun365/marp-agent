# バックエンド（AgentCore SDK・Strands Agents）

## Bedrock AgentCore SDK（Python）

### 基本構造
```python
from bedrock_agentcore import BedrockAgentCoreApp
from strands import Agent

app = BedrockAgentCoreApp()
agent = Agent(model=_get_model_id())

@app.entrypoint
async def invoke(payload):
    prompt = payload.get("prompt", "")
    stream = agent.stream_async(prompt)
    async for event in stream:
        yield event

if __name__ == "__main__":
    app.run()  # ポート8080でリッスン
```

### 必要な依存関係（requirements.txt）
```
bedrock-agentcore
strands-agents
tavily-python
```
※ fastapi/uvicorn はSDKに含まれているため不要。
※ `botocore[crt]` は `pyproject.toml` に追加済み。

### エンドポイント
- `POST /invocations`: エージェント実行
- `GET /ping`: ヘルスチェック

### アクション一覧

リクエストボディの `action` フィールドで処理を分岐する。

| アクション | 説明 | レスポンスtype |
|-----------|------|---------------|
| `chat`（デフォルト） | エージェントとの会話・スライド生成 | `text`, `markdown`, `tool_use`, `done` |
| `export_pdf` | PDF生成（Marp CLI） | `progress`, `pdf` |
| `export_pptx` | PPTX生成（画像ベース、再現度100%） | `progress`, `pptx` |
| `export_pptx_editable` | 編集可能PPTX生成（LibreOffice依存、実験的） | `progress`, `pptx` |
| `share_slide` | S3にアップロードして公開URL取得 | `progress`, `share_result` |

※ `progress` イベントはSSEのコネクションを維持するためのkeep-aliveで、5秒ごとに送信する。エクスポート処理は `asyncio.run_in_executor` を使って別スレッドで実行するため、変換中もSSEストリームが途切れない。

---

## スライド生成の完了判定

- 成功は完成した `markdown` の送信で判定する。モデルの `end_turn`、SSEの `done`、接続終了だけでは完成とみなさない。
- `chat` で検索・URL取得・`output_slide` が始まった後、完成データなしで終了したら、モデルを問わず同じ履歴で1回だけ再開する。検査の差し戻し内容も履歴から引き継ぐ。
- 最後のイベント後に保存された完成データを先に回収し、完成済みの処理を再試行しない。再試行しても未完成なら `error` を返す。通信エラーは再試行対象に含めない。
- フロントエンドは、その依頼で空白以外のMarkdownを受信したときだけ「スライドを作成しました」と表示する。生成開始後にデータなしで終了した場合は、通常のエラー表示へ戻す。
- 再試行中も、画面へ送らないモデルイベントが続く場合を含めてkeep-aliveを送る。
- 回帰テストは `tests/test_agent.py` と `src/components/Chat/hooks/useChatMessages.submit.test.tsx` にある。

## Strands Agents

### 基本情報
- AWS が提供する AI エージェントフレームワーク
- Python で実装
- Bedrock モデルと統合

### 利用可能なモデル（Bedrock）

```python
# Grok 4.6（標準。Bedrock Mantle の us-west-2 でのみ提供）
"xai.grok-4.6"

# Kimi K2.5（設定保持・現在無効）
"moonshotai.kimi-k2.5"

# Claude Sonnet 4.6 / Sonnet 5 / Opus 4.6（設定保持・現在無効）
"arn:aws:bedrock:us-east-1:<account-id>:application-inference-profile/<profile-id>"

# GPT-5.6 Sol（Bedrock Mantle Responses API、設定保持・現在無効）
"openai.gpt-5.6-sol"

# GLM-5（設定保持・現在無効）
"zai.glm-5"
```

### モデル別の設定差異

| モデル | Strands provider / API | キャッシュ | 備考 |
|--------|-------------------------|-----------|------|
| Grok 4.6 | `OpenAIResponsesModel` / Mantle `/openai/v1` | なし | 標準。us-west-2 のみ |
| Kimi K2.5 | `BedrockModel` / native | なし | 設定保持・現在無効 |
| Claude Sonnet 4.6 | `BedrockModel` / native | `cache_prompt="default"`, `cache_tools="default"` | 設定保持・現在無効 |
| GPT-5.6 Sol | `OpenAIResponsesModel` / Mantle Responses | Strandsのキャッシュ引数なし、`stateful=False` | 設定保持・現在無効 |
| Claude Sonnet 5 / Opus 4.6 | `BedrockModel` / native | Sonnetと同じ | 設定保持・現在無効 |
| GLM-5 | `BedrockModel` / native | なし | 設定保持・現在無効 |

有効なのはGrok 4.6だけで、無効なモデルがAPIへ指定された場合もGrok 4.6へ正規化する。Sonnet 4.6は停止理由を付けてUIへ残すが選択できない。

Grokだけは`bedrock_mantle_config`を使わない。Strandsは、モデルIDが`openai.gpt-5.`で始まるときだけ
`/openai/v1`へ送り、それ以外は`/v1`へ送る。`xai.grok-4.6`は`/openai/v1`でしか応答しないため、
`base_url`と短期トークン（`aws_bedrock_token_generator.provide_token`）を自前で組み立てている。

Mantleは`bedrock:InvokeModel`では認可されない。実行ロールに`bedrock-mantle:CreateInference`と
`bedrock-mantle:CallWithBearerToken`が要る（`infra/lib/workload-access-stack.ts`）。

### フロントエンドからのモデル切り替え

リクエストごとにモデルを動的に切り替える実装パターンをまとめる。

#### フロントエンド（types.ts / ChatInput.tsx）

モデル選択肢は `types.ts` の `MODEL_OPTIONS` で一元管理する。選択肢が1つならセレクターを非表示にし、2つ以上なら同じUIを自動表示する。`shortLabel` でセレクターを閉じた状態の短いラベルを指定でき、`disabled` で表示を残したまま選択不可にできる。

```typescript
// types.ts - モデル選択肢の定義（ここを増減するだけでUIが自動対応）
export type ModelType = 'sonnet' | 'sonnet5' | 'kimi' | 'glm' | 'opus' | 'sol' | 'grok';

export interface ModelOption {
  value: ModelType;
  label: string;       // ドロップダウンに表示
  shortLabel?: string;  // セレクター閉じた状態で表示
  disabled?: boolean;   // 停止中は表示だけ残して選択不可
}

export const MODEL_OPTIONS: ModelOption[] = [
  { value: 'grok', label: '標準（Grok 4.6）', shortLabel: '標準' },
  { value: 'kimi3', label: '高品質（Kimi K3）', shortLabel: '高品質' },
  { value: 'sonnet', label: '高品質（Claude Sonnet 4.6） ※資金不足により停止中', shortLabel: '高品質', disabled: true },
  // { value: 'kimi', label: 'Kimi K2.5', shortLabel: 'Kimi' },
  // { value: 'glm', label: 'GLM 5', shortLabel: 'GLM 5' },
  // { value: 'sol', label: '最高品質（GPT-5.6 Sol）', shortLabel: '最高品質' },
];

// ChatInput.tsx - 複数モデルを有効にしたときだけセレクター表示
const showModelSelector = MODEL_OPTIONS.length > 1;
const modelLabel = currentModel?.shortLabel ?? currentModel?.label ?? modelType;

{showModelSelector && (
  <>
    <span className="hidden sm:inline text-xs">{modelLabel}</span>
    <select value={modelType} onChange={(e) => setModelType(e.target.value as ModelType)}>
      {MODEL_OPTIONS.map(opt => (
        <option key={opt.value} value={opt.value}>{opt.label}</option>
      ))}
    </select>
    <div className="w-px h-5 bg-gray-200 mx-1" />
  </>
)}

// APIコールにmodelTypeを渡す
await invokeAgent(prompt, markdown, callbacks, sessionId, modelType);
```

会話中にモデルを変えると別のAgentになり会話履歴が引き継がれないため、ユーザーが発言したあとはセレクターを無効化する。

```typescript
// ユーザー発言があるかで判定（初期メッセージは除外）
const hasUserMessage = messages.some(m => m.role === 'user');

disabled={isLoading || hasUserMessage}
title={hasUserMessage ? '会話中はモデルを変更できません' : '使用するAIモデルを選択'}
```

注意として、`messages.length > 0` だと初期メッセージ（アシスタントの挨拶）も含まれてしまうため、`messages.some(m => m.role === 'user')` でユーザー発言の有無を判定する。

#### API（agentCoreClient.ts）
```typescript
body: JSON.stringify({
  prompt,
  markdown: currentMarkdown,
  model_type: modelType,  // リクエストに含める
}),
```

#### バックエンド（config.py）
```python
def get_model_config(model_type: str = "grok") -> dict:
    normalized_model_type = normalize_model_type(model_type)
    if normalized_model_type == "sol":
        return {
            "provider": "mantle",
            "model_id": "openai.gpt-5.6-sol",
            "region": os.getenv("BEDROCK_MANTLE_REGION", "us-east-1"),
            "max_output_tokens": 32768,
        }
    return {
        "provider": "bedrock",
        "model_id": _get_required_model_id(
            MODEL_ENVIRONMENT_VARIABLES[normalized_model_type]
        ),
        ...,
    }

ENABLED_MODEL_TYPES = {
    "kimi",
    # "sonnet",
    # "sonnet5",
    # "glm",
    # "opus",
    # "sol",
}

def get_system_prompt(theme: str = "speee", model_type: str = "grok") -> str:
    model_prompt = MODEL_SPECIFIC_PROMPTS.get(model_type, "")
    return f"""共通プロンプト
    {model_prompt}"""

@app.entrypoint
async def invoke(payload, context=None):
    model_type = payload.get("model_type", "grok")
    theme = payload.get("theme", "border")
    agent = get_or_create_agent(session_id, model_type, theme)
```

`session/manager.py`の`_create_model()`は`provider`で分岐し、再有効化した場合はSolだけ`OpenAIResponsesModel`へ`bedrock_mantle_config`と`max_output_tokens`を渡す。現在有効なKimi K2.5には、短いキーワードでも要件確認を挟まず、原則Web検索から`output_slide`まで同じ応答内で完了する自律実行ルールを追加する。枚数未指定時は原則8枚、最大10枚とし、従来の文章量・見出し・表現パターン調整も併用する。

`output_slide.configure_slide_validation()`でも、KimiとSolの枚数未指定時は10枚を上限として検証する。プロンプトだけで上限を超えた場合は、ツールからの修正指示を受けてモデル自身が内容を統合し、ユーザーへ枚数確認を戻さない。

### 新モデル追加時のチェックリスト

新しいモデルを追加する際は、以下のファイルを更新する。

| ファイル | 修正内容 |
|---------|---------|
| `src/components/Chat/types.ts` | `ModelType` 型と `MODEL_OPTIONS` に追加（型定義の一元管理場所） |
| `agent/config.py` | `get_model_config()` に新モデルの設定を追加 |
| `agent/session/manager.py` | native以外のproviderなら生成分岐を追加 |
| `infra/lib/agent-stack.ts` | モデルID、環境変数、必要なIAM権限を追加 |
| `requirements.txt` / `pyproject.toml` | providerのextra依存を追加 |
| `tests/` | 設定・provider生成・UI選択肢のテストを追加 |

※ `agentCoreClient.ts` は `types.ts` から `export type { ModelType }` で再エクスポートしているため、`types.ts` を変更すれば足りる。`ChatInput.tsx` は `MODEL_OPTIONS` をループ描画しているため、選択肢の追加は不要。

未リリースモデルには次のように先行対応できる。
- リリース前でもモデルIDを設定しておける
- Bedrockがモデルを認識できないと `ValidationException: The provided model identifier is invalid` エラーになる
- フロントエンドの `onError` コールバックでエラーメッセージを判定し、分かりやすいメッセージを疑似ストリーミングで表示する

```typescript
// useChatMessages.ts - onErrorコールバック内
onError: (error) => {
  const errorMessage = error instanceof Error ? error.message : String(error);
  const isModelNotAvailable = errorMessage.includes('model identifier is invalid');
  const displayMessage = isModelNotAvailable
    ? MESSAGES.ERROR_MODEL_NOT_AVAILABLE  // 「選択されたモデルは現在利用できません...」
    : MESSAGES.ERROR;

  // 疑似ストリーミングでエラーメッセージを表示
  // 注意: finallyブロックとの競合を避けるため、isStreamingチェックを緩和
  const streamErrorMessage = async () => {
    setMessages(prev => [...prev.filter(msg => !msg.isStatus),
      { role: 'assistant', content: '', isStreaming: true }]);
    for (const char of displayMessage) {
      await new Promise(resolve => setTimeout(resolve, 30));
      // isStreamingチェックを削除（finallyが先に実行されてfalseになるため）
      setMessages(prev => prev.map((msg, idx) =>
        idx === prev.length - 1 && msg.role === 'assistant'
          ? { ...msg, content: msg.content + char } : msg
      ));
    }
    // ...
  };
  streamErrorMessage();
}
```

注意点として、`finally` ブロックとの競合がある。`onError` コールバック内の `streamErrorMessage()` は非同期関数だが、`await` されずに呼ばれるため、`finally` ブロックが先に実行されて `isStreaming: false` になる。疑似ストリーミングのループ内で `isStreaming` をチェックしていると、テキストが追加されなくなる。

```typescript
// NG: finallyブロックでisStreaming: falseにされた後、条件がfalseになる
idx === prev.length - 1 && msg.role === 'assistant' && msg.isStreaming

// OK: isStreamingチェックを削除
idx === prev.length - 1 && msg.role === 'assistant'
```

### Agent作成
```python
from strands import Agent

agent = Agent(
    model=_get_model_id(),
    system_prompt="あなたはアシスタントです",
)
```

### ストリーミング
```python
async for event in agent.stream_async(prompt):
    if "data" in event:
        print(event["data"], end="", flush=True)
```

### イベントタイプ
- `data`: テキストチャンク
- `current_tool_use`: ツール使用情報
- `result`: 最終結果

### 会話履歴の保持（セッション管理）

Strands Agentは同じインスタンスを使い続けると会話履歴を自動的に保持する。複数のユーザーやセッションに対応するには、セッションIDごとにAgentインスタンスを管理する方式が適している。

#### AgentCore Runtimeのスティッキーセッション機能（重要）

AgentCore RuntimeはHTTPヘッダーでセッションIDを渡すことで、同じセッションIDのリクエストを同じコンテナへルーティングする（スティッキーセッション）。これにより、メモリ内のAgentインスタンスが保持され、会話履歴が維持される。

リクエストボディに `session_id` を入れてもスティッキーセッションは機能しないため、**必ずHTTPヘッダーで渡すこと**。

#### フロントエンド実装

```typescript
// App.tsx - 画面読み込み時にセッションIDを生成
const [sessionId] = useState(() => crypto.randomUUID());

// HTTPヘッダーでセッションIDを渡す（スティッキーセッション用）
const response = await fetch(url, {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${accessToken}`,
    'Content-Type': 'application/json',
    // ★ このヘッダーが重要！ボディに入れてもスティッキーセッションは効かない
    'X-Amzn-Bedrock-AgentCore-Runtime-Session-Id': sessionId,
  },
  body: JSON.stringify({ prompt, markdown }),
});
```

#### バックエンド実装

```python
# セッションごとのAgentインスタンスを管理
_agent_sessions: dict[str, Agent] = {}

def get_or_create_agent(session_id: str | None) -> Agent:
    """セッションIDに対応するAgentを取得または作成"""
    if not session_id:
        return Agent(model=MODEL_ID, system_prompt=PROMPT, tools=TOOLS)

    if session_id in _agent_sessions:
        return _agent_sessions[session_id]

    agent = Agent(model=MODEL_ID, system_prompt=PROMPT, tools=TOOLS)
    _agent_sessions[session_id] = agent
    return agent

@app.entrypoint
async def invoke(payload, context=None):
    # セッションIDはHTTPヘッダー経由でcontextから取得
    session_id = getattr(context, 'session_id', None) if context else None
    agent = get_or_create_agent(session_id)
    # ...
```

#### セッションの有効期限

- 非アクティブタイムアウトは15分で、15分間リクエストがないとコンテナが終了する
- 最大継続時間は8時間で、どれだけアクティブでも8時間でコンテナが終了する

コンテナが再起動するとメモリ内のAgent（セッション）は消える点に注意が必要。永続化が必要な場合はDynamoDBなどを検討する。

### SSEレスポンス形式（AgentCore経由）

AgentCore Runtime経由でストリーミングする場合、以下の形式でイベントが返される。

```
data: {"type": "text", "data": "テキストチャンク"}
data: {"type": "tool_use", "data": "ツール名"}
data: {"type": "markdown", "data": "生成されたマークダウン"}
data: {"type": "tweet_url", "data": "https://twitter.com/intent/tweet?text=..."}
data: {"type": "progress", "message": "PPTX変換中..."}
data: {"type": "error", "error": "エラーメッセージ"}
data: {"type": "done"}
```

#### イベント送信の最適化

- `tool_use` の重複はフロントエンド側で吸収する。LLMのストリーミングでは同一ツールの `current_tool_use` イベントがチャンクごとに発生するため、バックエンドで重複排除すると入力が完成する前のチャンクだけを採用する危険がある。フロントエンドではステータスを重複追加せず、`output_slide` のTipsタイマーも開始済みなら再起動しない。最初のイベントから3秒後にTipsを表示し、以降5秒ごとに切り替える
- マークダウンはエージェント完了時の `result` イベントで即座に送信する。あわせて、ストリーム終了後のフォールバックも残しておく

```python
async for event in stream:
    elif "current_tool_use" in event:
        tool_name = tool_info.get("name", "unknown")
        tool_input = tool_info.get("input", {})
        # ⚠️ バックエンドで重複スキップしない！inputが段階的にビルドされるため
        # 最初のチャンクではqueryが空 → フロントにイベントが送信されない問題が起きる
        if tool_name == "web_search":
            if isinstance(tool_input, dict) and "query" in tool_input:
                yield {"type": "tool_use", "data": tool_name, "query": tool_input["query"]}
        else:
            yield {"type": "tool_use", "data": tool_name}

    elif "result" in event:
        # ツール結果テキストを送信
        ...
        # ツール完了直後にマークダウンを即送信
        generated_markdown = get_generated_markdown()
        if generated_markdown:
            yield {"type": "markdown", "data": generated_markdown}
            reset_generated_markdown()
```

### resultイベントからのテキスト抽出

ツール使用後にLLMが追加のテキストを返す場合、`data` イベントではなく `result` イベントに含まれることがある。
`result.message.content` からテキストを抽出する処理が必要になる。

```python
elif "result" in event:
    result = event["result"]
    if hasattr(result, 'message') and result.message:
        for content in getattr(result.message, 'content', []):
            if hasattr(content, 'text') and content.text:
                yield {"type": "text", "data": content.text}
```

### web_searchのエラーハンドリング（レートリミット対応）

Tavily APIのレートリミット（無料枠超過）を検出し、ユーザー向けの分かりやすいメッセージを返す。

```python
# 複数APIキーで順番に試行（無料枠の月1000クレジット制限対策）
for client in tavily_clients:
    try:
        results = client.search(query=query, max_results=3, search_depth="basic")
        results_str = str(results).lower()
        if "usage limit" in results_str or "exceeds your plan" in results_str:
            continue  # 次のキーで再試行
        # 検索結果をテキストに整形して返却...
    except Exception as e:
        error_str = str(e).lower()
        if "rate limit" in error_str or "429" in error_str or "quota" in error_str or "usage limit" in error_str:
            continue  # 次のキーで再試行
        return f"検索エラー: {str(e)}"
# 全キー枯渇
return "現在、利用殺到でみのるんの検索API無料枠が枯渇したようです。修正をお待ちください"
```

システムプロンプトにもエラー時の対応ルールを追加している。

```
## 検索エラー時の対応
web_searchツールがエラーを返した場合：
1. エラー原因をユーザーに伝える
2. 一般的な知識や推測でスライド作成せず、修正待ちを案内
3. スライド作成は行わず、エラー報告のみで終了
```

### 登録ツール一覧

| ツール名 | 説明 |
|----------|------|
| `web_search` | Tavily APIでWeb検索（複数APIキーフォールバック対応） |
| `output_slide` | 生成したMarpマークダウンを出力（ページあふれチェック付き） |
| `generate_tweet_url` | スライド内容からツイートURL生成 |
| `http_request` | カスタムHTTPツール（大きなレスポンスはHaikuで要約）。Webページ取得等に使用 |

### http_request のHaiku要約ラッパー

`strands_tools` のビルトイン `http_request` はWebページ全文をツール結果として返すため、会話履歴のトークンが膨らむ原因になっていた。カスタムラッパー（`tools/http_request.py`）で大きなレスポンスをHaikuで要約し、コストを削減している。

#### 導入背景（2026-02-20分析）

2/19の高コストセッションを分析した結果、以下が判明した。
- `http_request` が1回あたり15,000〜19,000文字のWebページ全文を返していた
- その結果が `output_slide` のページあふれリトライで毎回LLMに再送信され、ピーク時は69,728文字（約35,000トークン）のinputになっていた
- 1セッションで31回のLLMコールが発生し、セッション単価が平均の約2倍になっていた

#### 実装

```python
# tools/http_request.py
SUMMARIZE_THRESHOLD = 5000   # この文字数以下はそのまま返す
HAIKU_INPUT_LIMIT = 50000    # Haiku要約への入力上限
HAIKU_MODEL_ID = "us.anthropic.claude-haiku-4-5-20251001-v1:0"

@tool
def http_request(url: str, method: str = "GET") -> str:
    response = requests.request(method, url, timeout=30)
    content = response.text
    # HTMLはタグ除去してテキスト化
    if "text/html" in response.headers.get("Content-Type", ""):
        content = _html_to_text(content)
    # 大きいレスポンスはHaikuで要約
    if len(content) > SUMMARIZE_THRESHOLD:
        summary = _summarize_with_haiku(content[:HAIKU_INPUT_LIMIT])
        content = f"（Webページの要約 - 元の文字数: {len(response.text)}）\n\n{summary}"
    return f"Status: {response.status_code}\n\n{content}"
```

- `__init__.py` で `from strands_tools import http_request` を `from .http_request import http_request` に差し替える
- 要約に失敗した場合はフォールバックとして5,000文字で切り詰める

#### コスト試算

| 項目 | 要約なし（Sonnet再送） | 要約あり（Haiku 1回） |
|------|---------------------|---------------------|
| 18K文字 × Sonnet 4回 | ~$0.108 | - |
| Haiku要約1回 | - | ~$0.015 |
| 差額 | | 約85%削減 |

### ページあふれチェック（output_slide内蔵）

`output_slide` ツールにページあふれの自動検証機能を組み込んでおり、スライド出力時に次の2点を自動チェックする。

1. 行数チェックとして、各スライドのコンテンツ行数が9行以内かを確認する
2. 折り返しチェックとして、1行の表示幅が半角48文字（全角24文字）を超える場合は折り返しによる追加行数を加算する

#### チェック対象外のスライド

- タイトル（`_class: top`）、セクション区切り（`_class: lead`）、裏表紙（`_class: end`）、参考文献（`_class: tinytext`）

#### リトライ制御

- 超過を検出したときはエラーメッセージを返し、Agentが自動修正して再出力する
- 無限ループを防ぐため、最大2回までリジェクトし、3回目は警告ログを出して受け入れる
- リトライカウンターは `reset_generated_markdown()` でリセットする

#### 表示幅の計算

- `unicodedata.east_asian_width()` で全角を2、半角を1として判定する
- マークダウン装飾（`**太字**`、`- ` 箇条書きなど）を除去して表示テキストの幅を計算する
- テーブル行はセル幅の計算が複雑なため、折り返し計算の対象外とする

---

### 参考資料PDFアップロード（Phase 1）

ユーザーがPDFを添付してメッセージを送信すると、バックエンドでテキストを抽出してプロンプトに付加する。

#### ペイロード

```json
{
  "prompt": "この資料をもとにスライドを作成してください",
  "reference_file": {
    "file_name": "proposal.pdf",
    "content_type": "application/pdf",
    "base64_data": "JVBERi0xLjQK...",
    "size": 1234567
  }
}
```

#### 処理フロー（agent.py）

1. `reference_file` があればBase64デコードして `/tmp` に保存する
2. `pdfplumber` でテキストを抽出する（最大50,000文字、超過時は「以降省略」とする）
3. 抽出したテキストをユーザーメッセージの前に付加する
4. エフェメラルストレージ上の一時ファイルを削除する
5. 抽出できたテキストがゼロの場合は警告メッセージを表示して続行する

#### エラーハンドリング

| ケース | 対処 |
|--------|------|
| ファイルサイズ超過（10MB） | エラーイベントを返してreturn |
| テキスト抽出ゼロ（画像PDF等） | 警告テキストを出力して続行 |
| PDF読み取り失敗 | エラーテキストを出力して続行 |

### エクスポート処理のSSE keep-alive

PDF/PPTX変換はMarp CLI（Chromium）で数十秒かかる。変換中にSSEストリームが無音になると、ネットワークが不安定なときにコネクションが切れるため、5秒ごとにkeep-aliveイベントを送信する。

```python
import asyncio

async def _wait_with_keepalive(task, format_name):
    """タスク完了を待ちつつ、5秒ごとにSSE keep-aliveイベントをyield"""
    while not task.done():
        try:
            await asyncio.wait_for(asyncio.shield(task), timeout=5.0)
        except asyncio.TimeoutError:
            yield {"type": "progress", "message": f"{format_name}変換中..."}

# エクスポート処理での使用例
loop = asyncio.get_event_loop()
task = loop.run_in_executor(None, generate_pptx, current_markdown, theme)
async for event in _wait_with_keepalive(task, "PPTX"):
    yield event  # 5秒ごとにprogressイベント送信
pptx_bytes = task.result()
```

フロントエンド側のSSEパーサーは未知の `type` を無視するため、`progress` イベントを追加してもフロントエンドの変更は不要。

### メインストリーミングのSSE keep-alive

エージェントのメインストリーミング（`stream_async`）でも同じkeep-aliveの問題が起きる。Strandsはツール引数の生成中にイベントをyieldしないため、16ページのタイムテーブルのような大きなスライドのMarpマークダウンをtool引数として生成している間に、フロントエンドの60秒のSSEタイムアウトに達することがある。

対策として、`asyncio.wait` とタイムアウトを使い、10秒ごとにkeep-aliveを送信する。

```python
STREAM_KEEPALIVE_INTERVAL = 10.0
_STREAM_SENTINEL = object()

async def _safe_anext(aiter):
    try:
        return await aiter.__anext__()
    except StopAsyncIteration:
        return _STREAM_SENTINEL

# ストリーミングループ
stream_iter = stream.__aiter__()
pending = asyncio.ensure_future(_safe_anext(stream_iter))

while True:
    done, _ = await asyncio.wait({pending}, timeout=STREAM_KEEPALIVE_INTERVAL)
    if not done:
        yield {"type": "progress", "message": "処理中..."}
        continue
    event = pending.result()
    if event is _STREAM_SENTINEL:
        break
    # ... イベント処理 ...
    pending = asyncio.ensure_future(_safe_anext(stream_iter))
```

`progress` イベントはフロントエンドの `handleEvent` で `default` ケースに入り、`content`/`data` フィールドがないため何も表示されず無視される。SSEパーサーのタイムアウトタイマーだけがリセットされる。

### ツール駆動型のマークダウン出力

マークダウンをテキストでストリーミング出力すると、フロントエンド側での除去処理が複雑になる。
代わりに `output_slide` ツールを使ってマークダウンを出力し、フロントエンドでは `tool_use` イベントを検知してステータスを表示する方式が適している。

```python
# スライド出力用のグローバル変数
# NOTE: ContextVarはStrands Agentsがツールを別スレッドで実行するため値が共有されない
_generated_markdown: str | None = None

@tool
def output_slide(markdown: str) -> str:
    """生成したスライドのマークダウンを出力します。"""
    global _generated_markdown
    _generated_markdown = markdown
    return "スライドを出力しました。"
```

Strands Agentsはツールを別スレッドで実行するため、`contextvars.ContextVar` で値をセットしてもメインスレッドから参照できない。そのためグローバル変数を使用する。AgentCore Runtimeはリクエストごとに独立したコンテナで動作するため並行性の問題はなく、output_slide、web_search、generate_tweet_url の全ツールで同じパターンを適用している。

また、イベントのペイロードは `content` または `data` フィールドに格納されるため、両方に対応するコードが必要になる。

```typescript
const textValue = event.content || event.data;
```

---

## コスト最適化

### トークン消費の構造

1リクエストあたりのトークン消費は以下で構成され、Strands EMFメトリクスで計測できる。

| 要素 | 概算トークン数 | 備考 |
|------|--------------|------|
| System Prompt + ツール定義 | 2,000-3,000 | キャッシュ対象 |
| Web検索結果 | ~2,000 | 最大の削減ポイント |
| 会話履歴 | 可変（無制限だと200K超も） | ターンが増えると累積 |
| ユーザーメッセージ | ~300 | |
| 出力（スライドMD） | ~1,200 | |

### SlidingWindowConversationManager

Strands Agentsの組み込み機能で会話履歴を自動でトリミングする。

```python
from strands.agent.conversation_manager import SlidingWindowConversationManager

agent = Agent(
    model=model,
    system_prompt=SYSTEM_PROMPT,
    tools=tools,
    conversation_manager=SlidingWindowConversationManager(window_size=6),
)
```

- `window_size=6` で古いメッセージを自動削除する（初期値10から調整。詳細は `docs/temp/temp-improvement.md` を参照）
- 実測では100K超のリクエスト（全体の10%）が50K以下に抑えられた
- フロントエンドが修正リクエスト時に最新のMarkdown全文を毎回送信するため、古い履歴が消えても会話は成立する

#### ⚠️ per_turn=True は使用禁止

`SlidingWindowConversationManager` の `per_turn` パラメータはStrandsの並列ツール実行と根本的に相性が悪いため、必ず `per_turn=False`（デフォルト）のままにする。

問題が起きる流れは次のとおり。
1. LLMが `web_search` ×2 を並列発行する
2. Strandsは各ツール結果を1件ずつ個別にセッション履歴に追加する
3. `per_turn=True` だと各LLMコール前にトリミングが走り、「ツール結果1件だけ」の中途半端な状態でLLMが呼ばれる
4. LLMは「情報不足」と判断して追加の `web_search` を発行し、正のフィードバックループに入る
5. 1セッションで web_search が16〜20回に増え、Tavily APIのレートリミットに達する

2026-02-20の実例として、`per_turn=True` に変更した直後のテストで、通常2〜4回の検索が16〜20回に急増した。さらに `output_slide` で "The tool result was too large!" エラーも発生し、即座に `per_turn=False` に戻して解消した。

### Markdown二重送信の回避

Agent履歴にスライド内容が残っている既存セッションでは、Markdownの付加をスキップする。

```python
# 新規セッションまたは履歴がない場合のみフロントからのMarkdownを結合
if current_markdown and not agent.messages:
    user_message = f"現在のスライド:\n```markdown\n{current_markdown}\n```\n\nユーザーの指示: {user_message}"
```

### System Prompt圧縮のポイント

- Marpフォーマットの詳細サンプルコードを最小限に抑える
- 重複している指示を統合する
- 実測では3,073トークンから2,043トークンへ削減できた（-33.5%）

### CloudWatch Log Insightsでのトークン計測

AgentCoreの `print()` 出力はOTelログストリームに載らない。代わりにStrands Agents組み込みのEMF（Embedded Metric Format）を使う。

```
# EMFメトリクス名
strands.event_loop.input.tokens
strands.event_loop.output.tokens
strands.event_loop.cache_read.input.tokens
strands.event_loop.cache_write.input.tokens
strands.model.time_to_first_token
```

```sql
-- CloudWatch Log Insightsクエリ例
filter @message like /strands.event_loop.input.tokens/
| fields @timestamp, @message
| sort @timestamp desc
| limit 50
```

EMFデータはJSON内のネスト構造（`Sum`, `Max`, `Min`, `Count`）で格納される。Pythonなどでパースする際は `parsed['strands.event_loop.input.tokens']['Sum']` で取得する。

### Web検索サブエージェント化の検証結果（断念）

Web検索結果のトークンを削減するため、DeepSeek V3.2のサブエージェントによる処理を検証したが、品質低下が許容範囲を超えるため断念した。

#### 検証した2つのアプローチ

| アプローチ | プロンプト | 結果 |
|-----------|---------- |------|
| 要約パターン | 「箇条書き3〜5項目に要約」 | 情報量75%減、スライドの深みが失われる |
| ノイズ除去パターン | 「広告・ナビ等の不要部分のみ除去、重要情報は原文保持」 | 情報量は維持されるが、全体的な品質低下 |

#### 技術的には動作する

```python
# サブエージェントの基本パターン
from strands import Agent, tool
from strands.models import BedrockModel

def _create_search_agent() -> Agent:
    # 並列呼び出し対応のため毎回新規作成（シングルトンだとConcurrent invocationsエラー）
    return Agent(
        model=BedrockModel(model_id="deepseek.v3.2"),
        system_prompt="検索結果を整理する指示...",
        tools=[web_search],
        callback_handler=None,  # 親Agentへのイベント伝播を遮断
    )

@tool
def search_and_summarize(query: str) -> str:
    agent = _create_search_agent()
    result = agent(f"「{query}」について検索してください。")
    return str(result)
```

#### 判明した制約

| 制約 | 詳細 |
|------|------|
| 品質低下は不可避 | プロンプトをどう工夫しても、サブエージェントを経由するだけで全体的な品質が低下する |
| イベント非伝播 | サブAgent内部のツール呼び出しイベントは親Agentのcallback_handlerに伝播しない（Strands仕様） |
| 並列呼び出し | 同じAgentインスタンスの並列呼び出しは`Concurrent invocations not supported`エラー。毎回新規作成で回避 |
| フロント通知 | `search_and_summarize`のquery引数を`web_search`としてフロントに送信する互換性マッピングが必要 |

#### 結論

サブエージェント化によるトークン削減は、スライド生成のように品質が重要な用途には向かない。コスト削減は履歴トリミング（施策2）やキャッシュ最適化（施策4）など、情報を加工しない手法で対応するのが適切。

ただし、例外として http_request のHaiku要約は有効。メインエージェントのコアタスクに直結するWeb検索結果と異なり、http_request で取得するWebページ全文にはナビやフッターなどのノイズが多い。そのためHaikuで要約しても情報の質は維持され、むしろスライド作成に必要な情報が凝縮される。要約の対象がエージェントの参考情報となる入力データか、生成物となる出力データかで効果が変わる点に注意が必要。

### cache_writeの値 = System Prompt + Tools定義のサイズ

新規セッション開始時の `cache_write` の値が、System Prompt とツール定義を合わせたトークン数に相当する。この値を追うことで、プロンプト圧縮の効果を定量的に計測できる。

| 構成 | cache_write値 |
|------|-------------|
| Sonnet（圧縮前） | ~3,073 |
| Sonnet（圧縮後） | ~2,043 |
| Opus（圧縮前） | ~6,146 |

### ⚠️ Prompt cachingの最低ライン（1024トークン）

Bedrockのprompt cachingは、ツール定義の合計トークンが1024以上ないと機能しない。これを下回るとCache Write/Readの費用がゼロになり、キャッシュが完全に停止する。

#### 設計意図：スライドルールをツールdocstringに分散している理由

`config.py` のシステムプロンプトは意図的にペルソナとテーマ変数のみの最小限にとどめ、スライドフォーマットルールや構成テクニックは各ツールのdocstringに記述している。

これはBedrockのprompt cachingを確実に有効化するため。

```
システムプロンプト（config.py）:  ~50トークン（ペルソナ＋テーマ変数のみ）
output_slide のdocstring:        ~500トークン（Marpルール・構成テクニック）
web_search のdocstring:          ~150トークン（使い方ルール）
http_request のdocstring:        ~200トークン（使用条件・制約）
generate_tweet_url のdocstring:  ~80トークン（フォーマット）
─────────────────────────────────────────────
ツール定義合計:                   ~1,000トークン以上（1024超えを確保）
```

この設計には次の3つの利点がある。
1. キャッシュが安定して動作し、Cache Read（90%オフ）が毎ターン適用される
2. docstringを「キャッシュトークン数を水増しするため」ではなく「そのツールを使うときの正しいルール」として本来の意図で書ける
3. ルールと実装が近い場所に置かれ、output_slideのルールがoutput_slideのファイルに収まるため、可読性と保守性が高まる

#### 注意：ツールをシンプルなカスタム実装に置き換える際のリスク

`strands_tools.http_request`（21パラメータ / ~884トークン）のように情報量の多いビルトインツールをシンプルなカスタムツールへ置き換えると、トークン数が大きく減って合計が1024を割り込み、キャッシュが停止することがある。

2026-02-21の実例では、http_requestをカスタム実装へ置き換えた際にツール合計が~1096から~302トークンへ減少し、キャッシュが完全に停止した。Cost ExplorerのCacheWrite/CacheReadがゼロになったことで発覚し、`output_slide` のdocstringにMarpルールを移して合計1024超えを回復させた。

診断するには、Cost Explorerでモデル別にCacheWrite値を確認し、ゼロになった日付のコミットを調査する。

---

## Observability（OTELトレース）

AgentCore Observability でトレースを出力するには、以下の3つすべてが必要。

### 1. requirements.txt

```
strands-agents[openai,otel]   # Mantle Responses API用OpenAI providerとOTELを有効化
aws-opentelemetry-distro      # ADOT
```

### 2. Dockerfile

```dockerfile
# OTELの自動計装を有効にして起動
CMD ["opentelemetry-instrument", "python", "agent.py"]
```

`python agent.py` だけではOTELトレースが出力されない点に注意する。

### 3. CDK環境変数

```typescript
environmentVariables: {
  AGENT_OBSERVABILITY_ENABLED: 'true',
  OTEL_PYTHON_DISTRO: 'aws_distro',
  OTEL_PYTHON_CONFIGURATOR: 'aws_configurator',
  OTEL_EXPORTER_OTLP_PROTOCOL: 'http/protobuf',
}
```

### 確認方法

CloudWatch Console → Bedrock AgentCore GenAI Observability → Agents View / Sessions View / Traces View
