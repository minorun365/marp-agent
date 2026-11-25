# フロントエンド（React・Tailwind）

## Tailwind CSS v4

### Vite統合
```typescript
// vite.config.ts
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

### カスタムカラー定義
```css
/* src/index.css */
@import "tailwindcss";

@theme {
  --color-brand-blue: #0e0d6a;
}
```

### グラデーション定義
```css
/* カスタムクラスとして定義 */
.bg-brand-gradient {
  background: linear-gradient(to right, #1a3a6e, #5ba4d9);
}

.btn-brand {
  background: linear-gradient(to right, #1a3a6e, #5ba4d9);
  transition: all 0.2s;
}

.btn-brand:hover {
  background: linear-gradient(to right, #142d54, #4a93c8);
}
```

### 使用方法
```jsx
<header className="bg-brand-gradient">ヘッダー</header>
<button className="btn-brand text-white">送信</button>
```

---

## フロントエンド構成

### コンポーネント構成
```
src/
├── App.tsx              # メイン（タブ切り替え、状態管理）
├── components/
│   ├── Chat/            # チャットUI（分割済み）
│   │   ├── index.tsx    # メインコンポーネント
│   │   ├── ChatInput.tsx
│   │   ├── MessageList.tsx
│   │   ├── MessageBubble.tsx
│   │   ├── StatusMessage.tsx
│   │   ├── constants.ts # TIPS, MESSAGES定数
│   │   ├── types.ts     # 型定義
│   │   └── hooks/       # useChatMessages, useTipRotation, useStreamingText
│   └── SlidePreview.tsx # スライドプレビュー
└── hooks/
    ├── useAgentCore.ts  # re-export
    ├── api/             # agentCoreClient, exportClient
    ├── streaming/       # sseParser
    └── mock/            # mockClient
```

### Chatコンポーネントの設計

Chat/index.tsx はUIのレンダリングだけを担う約40行の薄いコンポーネントになっている。
ロジックは `useChatMessages` カスタムフックに集約している。

- useChatMessages.ts はメッセージ管理、API呼び出し、ストリーミング処理を行う
- types.ts は `id` フィールドを持つ `Message` 型と `createMessage()` ヘルパーを定義する
  - IDはインクリメンタルカウンターで自動採番し、React keyに使う
- MessageBubble.tsx は `React.memo` でメモ化し、変更のないメッセージの再レンダリングを防ぐ
- ChatInput.tsx は `MAX_INPUT_LENGTH = 2000` の文字数制限を持ち、90%を超えると残り文字数を表示する

### 状態管理
- `markdown`: 生成されたMarpマークダウン
- `activeTab`: 現在のタブ（chat / preview）
- `isDownloading`: PDF/PPTX生成中フラグ

### ダウンロード機能
プレビュー画面のヘッダーにあるドロップダウンメニューからダウンロード形式を選べる。
全形式を App.tsx の `handleExport(format: 'pdf' | 'pptx' | 'pptx_editable', theme: string)` でまとめて処理する。
- バックエンドに `action: 'export_pdf'`、`'export_pptx'`、`'export_pptx_editable'` を送り、Marp CLI で変換する

| 形式 | 説明 | Marp CLIオプション |
|------|------|-------------------|
| PDF | PDF形式 | `--pdf` |
| PPTX（編集不可） | 画像ベースPPTX（再現度100%） | `--pptx` |
| PPTX（編集可能） | テキスト編集可能PPTX（崩れあり） | `--pptx --pptx-editable`（LibreOffice依存） |

iOS SafariではCSSの `:hover` がタップで正しく動かないため、ドロップダウンメニューは `:hover` ではなく `useState` を使ったクリック・タップ操作で実装している。メニューの開閉は `onClick` で制御し、外側をタップしたときに閉じる処理には `touchstart` イベントを使っている。

### ストリーミングUI実装パターン
```typescript
// メッセージを逐次更新（イミュータブル更新が必須）
setMessages(prev =>
  prev.map((msg, idx) =>
    idx === prev.length - 1 && msg.role === 'assistant'
      ? { ...msg, content: msg.content + chunk }
      : msg
  )
);
```

配列をシャローコピー（`[...prev]`）してオブジェクトを直接変更すると、React StrictModeで2回実行され文字がダブる。**必ず `map` とスプレッド構文でイミュータブルに更新する**。

### useMemoの依存配列バグ

派生値（derived value）を使った `useMemo` では、派生値自体を依存配列に含める必要がある。

```typescript
// 派生値を生成
const markdownWithTheme = useMemo(() => {
  if (!markdown) return '';
  // 旧スタイルのインラインディレクティブを統一クラスに正規化
  let normalized = markdown;
  normalized = normalized.replace(
    /<!-- _backgroundColor: #303030 -->\s*<!-- _color: white -->/g,
    '<!-- _class: lead -->'
  );
  // フロントマターのthemeを選択中テーマで上書き
  // ...
  return normalized;
}, [markdown, selectedTheme]);

// NG: 元の値だけ依存配列に入れると、selectedTheme変更で再計算されない
const slides = useMemo(() => {
  return renderSlides(markdownWithTheme);
}, [markdown]);  // ❌ markdownWithThemeの変更を検知できない

// OK: 派生値を依存配列に
const slides = useMemo(() => {
  return renderSlides(markdownWithTheme);
}, [markdownWithTheme]);  // ✅ selectedTheme変更 → markdownWithTheme変更 → slides再計算
```

状態を変えても UI が更新されない場合は、`useMemo` の依存配列を疑う。

### useEffectの依存配列による無限ループ

useEffect内で変更する状態を依存配列に含めると、無限ループが発生する。

```typescript
// ❌ 無限ループ: isLoadingを依存配列に含めている
useEffect(() => {
  if (!trigger || isLoading) return;

  const sendRequest = async () => {
    setIsLoading(true);  // これで依存配列が変化 → useEffect再発火
    await doSomething();
    setIsLoading(false); // またisLoadingが変化 → 条件を満たして再実行
  };

  sendRequest();
}, [trigger, isLoading]);  // ❌ isLoadingが依存配列にある

// ✅ 正しい実装: 内部で変更する状態は依存配列から除外
useEffect(() => {
  if (!trigger || isLoading) return;

  const sendRequest = async () => {
    setIsLoading(true);
    await doSomething();
    setIsLoading(false);
  };

  sendRequest();
// eslint-disable-next-line react-hooks/exhaustive-deps
}, [trigger]);  // ✅ triggerの変化時のみ発火
```

特定のアクション後にAPIリクエストが無限に送信される症状が出る。

以下のように対策する。
- useEffect内で `setState` する状態は依存配列に含めない
- リファクタリング時は元のコードの依存配列を正確に維持する
- ESLintの警告は必要に応じて `eslint-disable-next-line` で抑制する

### ステータスメッセージ後のテキスト表示

ツール使用後にLLMがエラー報告などの追加テキストを返す場合、ステータスメッセージの後に新しいメッセージとして追加する処理が必要になる。

```typescript
onText: (text) => {
  setMessages(prev => {
    // ステータスメッセージと非ステータスメッセージの位置を探す
    let lastStatusIdx = -1;
    let lastTextAssistantIdx = -1;
    for (let i = prev.length - 1; i >= 0; i--) {
      if (prev[i].isStatus && lastStatusIdx === -1) lastStatusIdx = i;
      if (prev[i].role === 'assistant' && !prev[i].isStatus && lastTextAssistantIdx === -1) {
        lastTextAssistantIdx = i;
      }
    }
    // ステータスの後にテキストがなければ新規メッセージを追加
    if (lastStatusIdx !== -1 && lastTextAssistantIdx < lastStatusIdx) {
      return [...prev, { role: 'assistant', content: text, isStreaming: true }];
    }
    // それ以外は既存メッセージに追加
    // ...
  });
};
```

### シマーエフェクト（ローディングアニメーション）

「考え中...」などのステータステキストに、光が左から右へ流れるエフェクトを当てている。

```css
/* src/index.css */
.shimmer-text {
  background: linear-gradient(
    90deg,
    #6b7280 0%,
    #6b7280 40%,
    #9ca3af 50%,
    #6b7280 60%,
    #6b7280 100%
  );
  background-size: 200% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: shimmer 1.5s ease-in-out infinite;
}

@keyframes shimmer {
  0% { background-position: 100% 0; }
  100% { background-position: -100% 0; }
}
```

以下のように使う。
```tsx
<span className="shimmer-text font-medium">{status}</span>
```

### ReactMarkdownでのカーソル表示

ストリーミング中のカーソル（▌）をReactMarkdownの外側に置くと、`<p>`タグの後ろに出て改行されてしまう。

```tsx
// NG: カーソルが次の行に折り返される
<ReactMarkdown>{message.content}</ReactMarkdown>
{message.isStreaming && <span>▌</span>}

// OK: カーソルをマークダウン文字列に含める
<ReactMarkdown>
  {message.content + (message.isStreaming ? ' ▌' : '')}
</ReactMarkdown>
```

### ReactMarkdownでリンクを新しいタブで開く

マークダウン内のリンクをクリックしたときに新しいタブで開くには、`components`プロパティでカスタムリンクレンダラーを設定する。

```tsx
<ReactMarkdown
  components={{
    a: ({ href, children }) => (
      <a href={href} target="_blank" rel="noopener noreferrer">
        {children}
      </a>
    ),
  }}
>
  {message.content}
</ReactMarkdown>
```

Xシェア機能のツイートリンクなど、外部サイトへのリンクを新しいタブで開きたいときに使う。

### TypeScript型インポートエラー（Vite + esbuild）

次のようなエラーが出ることがある。
```
Uncaught SyntaxError: The requested module '/src/hooks/useAgentCore.ts'
does not provide an export named 'ModelType'
```

原因はVite・esbuild・TypeScriptの型エクスポートの相性にある。
- `export type ModelType = ...` は型だけのエクスポートなので、コンパイル後のJSには残らない
- esbuildはこうした型エクスポートを適切に処理しないことがある
- Viteのデフォルトである `isolatedModules` モードで問題が起きやすい

以下のどちらかで解決できる。

1. 型をローカルで定義する。シンプルなので、2-3箇所でしか使わない場合はこの方法を推奨する。
   ```typescript
   // types.ts 内で直接定義
   type ModelType = 'sonnet' | 'sonnet5' | 'kimi' | 'glm' | 'opus' | 'sol' | 'grok';  // MODEL_OPTIONS で実際に有効な選択肢を管理
   ```

2. `import type` を使う。多くのファイルで使う場合はこの方法をとる。
   ```typescript
   import type { ModelType } from './types';
   ```

以下のように使い分ける。
- 2-3箇所でしか使わない場合はローカル定義にする
- 多くのファイルで使う場合や頻繁に変更される場合は `import type` で一元管理する

### タブ切り替え時の状態保持
```tsx
// NG: 条件レンダリングだとアンマウント時に状態が消える
{activeTab === 'chat' ? <Chat /> : <Preview />}

// OK: hiddenクラスで非表示にすれば状態が保持される
<div className={activeTab === 'chat' ? '' : 'hidden'}>
  <Chat />
</div>
<div className={activeTab === 'preview' ? '' : 'hidden'}>
  <Preview />
</div>
```

### フォーム要素の折り返し防止

モデルセレクターなどを追加すると、スマホ表示でボタンが狭くなりテキストが折り返されることがある。

```tsx
<button className="whitespace-nowrap px-4 sm:px-6 py-2">
  送信
</button>
```

以下のクラスで調整する。
- `whitespace-nowrap` でテキストの折り返しを防ぐ
- `px-4 sm:px-6` でスマホ表示のパディングを小さくする

`shrink-0` を使うとボタンが縮まなくなり、画面からはみ出す可能性があるため使わない。

### useStreamingText の isStreaming チェック競合

`streamText` 関数でエラーメッセージをストリーミング表示するとき、`isStreaming` をチェックしていると、`invokeAgent` 後の同期的な `setMessages` で `isStreaming: false` に設定されてしまい、ストリーミングが止まる。

```typescript
// NG: isStreamingチェックがあると、外部で先にfalseにされた場合に追加されなくなる
setMessages(prev =>
  prev.map((msg, idx) =>
    idx === prev.length - 1 && msg.role === 'assistant' && msg.isStreaming
      ? { ...msg, content: msg.content + char }
      : msg
  )
);

// OK: isStreamingチェックを削除
setMessages(prev =>
  prev.map((msg, idx) =>
    idx === prev.length - 1 && msg.role === 'assistant'
      ? { ...msg, content: msg.content + char }
      : msg
  )
);
```

エラー発生時にDevToolsコンソールにはエラーが表示されるのに、画面には何も表示されない症状が起きる。

`onError` コールバック内の `streamText()` は非同期で実行される一方、`invokeAgent` 後の処理が先に実行されて `isStreaming: false` に設定されるのが原因になっている。

### TIPSローテーション（シャッフルキュー方式）

スライド生成中に表示する豆知識（TIPS）は、最初の`output_slide`イベントから3秒後に表示し、以降5秒ごとに切り替える。シャッフルキュー方式で全メッセージを均等に巡回し、配列が空になったら再シャッフルする。

Kimi K2.5は大きなツール引数を複数のdeltaに分けるため、同じ`tool_use`イベントが複数回届く。`startTipRotation`は開始済みのtimeoutまたはintervalがあれば何もせず、最初のイベントを基準にしたタイマーを維持する。重複イベントごとにタイマーをリセットすると、Tipsの表示が後ろ倒しになる。

```typescript
// useTipRotation.ts
const shuffledQueueRef = useRef<number[]>([]);

const getNextTipIndex = useCallback((): number => {
  if (shuffledQueueRef.current.length === 0) {
    shuffledQueueRef.current = Array.from({ length: TIPS.length }, (_, i) => i);
    // Fisher-Yatesシャッフル
    for (let i = shuffledQueueRef.current.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [shuffledQueueRef.current[i], shuffledQueueRef.current[j]] =
        [shuffledQueueRef.current[j], shuffledQueueRef.current[i]];
    }
  }
  return shuffledQueueRef.current.pop()!;
}, []);

const startTipRotation = useCallback((setMessages) => {
  if (tipTimeoutRef.current || tipIntervalRef.current) return;
  // 最初のイベントから3秒後に表示を開始
}, [getNextTipIndex]);
```

### onTextコールバックでの全ステータス完了（重要）

テキスト受信（`onText`）はツール完了の目印になる。Strands SDKではツール実行が終わった後にLLMが次のテキストを生成するため、`onText` が呼ばれた時点でWeb検索やスライド生成といった進行中のステータスをすべて完了にする。

```typescript
onText: (text) => {
  setStatus('');
  stopTipRotation();  // TIPSローテーション停止
  setMessages(prev => {
    const msgs = prev.map(msg => {
      if (msg.isStatus && msg.statusText?.startsWith(MESSAGES.WEB_SEARCH_PREFIX)) {
        return { ...msg, statusText: MESSAGES.WEB_SEARCH_COMPLETED };
      }
      if (msg.isStatus && msg.statusText?.startsWith(MESSAGES.SLIDE_GENERATING_PREFIX)) {
        return { ...msg, statusText: MESSAGES.SLIDE_COMPLETED, tipIndex: undefined };
      }
      return msg;
    });
    // テキスト追加処理...
  });
},
```

`onMarkdown` はエージェント全体の完了時に送られる `result` イベントで送信されるため、ツール完了後にLLMがテキストを生成している間はまだ呼ばれない。`onMarkdown` だけに頼らず `onText` で先にスピナーを止めておけば、ユーザーにテキストが表示されるタイミングでスピナーも止まる。

### finallyブロックのスライドステータス安全弁

ストリーム切断やバックエンドエラーなどで `onMarkdown` が呼ばれなかった場合に備え、`handleSubmit` の `finally` ブロックでスライド生成ステータスを強制的に完了させる。

```typescript
finally {
  setIsLoading(false);
  setStatus('');
  stopTipRotation();
  setMessages(prev =>
    prev.map(msg => {
      if (msg.isStreaming) return { ...msg, isStreaming: false };
      if (msg.isStatus && msg.statusText?.startsWith(MESSAGES.SLIDE_GENERATING_PREFIX)) {
        return { ...msg, statusText: MESSAGES.SLIDE_COMPLETED, tipIndex: undefined };
      }
      return msg;
    })
  );
}
```

### ファイルアップロードUI（ChatInput）

参考資料のPDFを添付するための📎ボタンとファイルチップを実装している。

#### 型定義（types.ts）

```typescript
export interface ReferenceFile {
  file_name: string;
  content_type: string;
  base64_data: string;
  size: number;
}

export const MAX_FILE_SIZE = 10 * 1024 * 1024; // 10MB
```

#### UIレイアウト

```
         ┌────────────────────────────┐
         │ 📄 proposal.pdf (2.3MB) ✕  │  ← ファイル選択時のみ表示
         └────────────────────────────┘
┌──────────────────────────────────────────┐
│ [高品質 ▾] | [入力テキスト...        📎] │ [送信]
└──────────────────────────────────────────┘
```

- 📎ボタンは入力欄の右端にさりげなく配置し、通常時は `text-gray-300`、ホバー時は `text-gray-500` にする
- ファイル選択中は📎アイコンをアクセントカラーの `text-[#5ba4d9]` に変える
- ファイルチップは入力欄の上に表示し、📄絵文字・ファイル名・サイズ・✕ボタンを並べる
- テキストが空でもファイルが選択されていればデフォルトプロンプトで送信できる

#### バリデーション（フロントエンド側）

| チェック | 制限値 | 方法 |
|---------|--------|------|
| ファイル形式 | PDF のみ | `accept=".pdf"` + JS検証 |
| ファイルサイズ | 10MB | `file.size > MAX_FILE_SIZE` |

#### Base64変換（useChatMessages.ts）

`FileReader.readAsDataURL` で変換した後、data URLプレフィックスを取り除く。

```typescript
function fileToBase64(file: File): Promise<string> {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = () => resolve((reader.result as string).split(',')[1]);
    reader.onerror = reject;
    reader.readAsDataURL(file);
  });
}
```

### SSEアイドルタイムアウト

SSEストリームに2段階のアイドルタイムアウトを設定し、バックエンドが無応答の場合にユーザーへエラーメッセージを表示する。

```typescript
// agentCoreClient.ts
const SSE_IDLE_TIMEOUT_MS = 30_000;         // 初回イベント前: 30秒
const SSE_ONGOING_IDLE_TIMEOUT_MS = 60_000;  // イベント間: 60秒
```

`sseParser.ts` の `readSSEStream` が `Promise.race` でタイムアウトを検知し、`SSEIdleTimeoutError` をスローする。`useChatMessages.ts` の `catch` ブロックでこのエラーを判定し、`MESSAGES.ERROR_MODEL_THROTTLED`（「モデルが高負荷のようです…」）を表示する。

当初は初回10秒・イベント間60秒で実装したが、System Prompt圧縮で誤検知が起きたため一度削除した。その後、初回30秒・イベント間60秒へ調整して再実装している。
