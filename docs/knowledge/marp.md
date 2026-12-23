# Marp（CLI・Core・テーマ）

## Marp CLI

### 基本情報
- Markdown からスライドを生成するツール
- PDF / HTML / PPTX 出力に対応
- 公式: https://marp.app/

### Docker内での設定
```dockerfile
RUN apt-get update && apt-get install -y chromium libreoffice-impress
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
```

### 編集可能PPTX（`--pptx-editable`）

実験的機能だが、`--pptx --pptx-editable` オプションで PowerPoint 上でテキスト編集できる PPTX を生成できる。

- 依存関係として LibreOffice Impress が必要になるため、Dockerfile に `libreoffice-impress` を追加している
- 内部で Marp CLI が LibreOffice を使い、画像ベースの PPTX を編集可能な形式へ変換する仕組みになっている
- テーマのスタイルが崩れる場合があり、再現度は画像ベースの PPTX の方が高い
- LibreOffice の変換に時間がかかるため、`timeout=120` を設定している

### Marp フロントマター
```yaml
---
marp: true
theme: border
size: 16:9
paginate: true
---
```

### 組み込みテーマ
| テーマ | 特徴 |
|--------|------|
| default | シンプルな白背景 |
| gaia | クラシックなデザイン |
| uncover | ミニマル・モダン |

### テーマ統一ディレクティブ

border、gradient、beam、speee の全テーマで統一された CSS クラスベースのディレクティブを使い、テーマを切り替えても互換性を保てるようにしている。

| 用途 | ディレクティブ |
|------|-------------|
| タイトルスライド | `<!-- _class: top --><!-- _paginate: skip -->` |
| セクション区切り | `<!-- _class: lead -->` |
| 裏表紙 | `<!-- _class: end --><!-- _paginate: skip -->` |
| 参考文献スライド | `<!-- _class: tinytext -->` |

各テーマの CSS で `.top` / `.lead` / `.end` / `.tinytext` クラスをテーマの世界観に合わせてスタイリングしている。

### borderテーマ（コミュニティテーマ）

本プロジェクトで採用しているカスタムテーマだ。

特徴:
- グレーのグラデーション背景（`#f7f7f7` → `#d3d3d3`）
- 濃いグレーの太枠線（`#303030`）
- 白いアウトライン
- Inter フォント（Google Fonts）
- `.lead` は暗い枠線色（`#303030`）の背景に白テキスト、中央揃え
- `.tinytext` は参考文献用の小さいテキスト

ファイル配置:
- `src/themes/border.css` はフロントエンド（Marp Core）用
- `agent/border.css` は PDF/PPTX 生成（Marp CLI）用

参考: https://rnd195.github.io/marp-community-themes/theme/border.html

### カスタムテーマのBase64埋め込み

背景画像を含むテーマをポータブルにするには、Base64 データ URI に変換して埋め込む。

```bash
# 画像をBase64変換
base64 -i background.png | tr -d '\n' > bg_b64.txt

# CSSのURL置換
url('../img/background.png')
↓
url('data:image/png;base64,{Base64データ}')
```

画像が複数あると CSS ファイルが数 MB 級になるため、Git で管理する際は注意が必要だ。

### Gaiaベーステーマの注意点（Speee等）

`@import "default"` を使わない Gaia ベースのテーマは、リストの余白やビュレット位置のデフォルトスタイルが欠落する。以下を明示的に設定する必要がある。

```css
/* リストの左パディングとビュレット位置 */
ul, ol {
  padding-left: 0;
  list-style-position: inside;
  margin-top: 0.6em;
}

/* ネストリストのインデント */
ul ul, ul ol, ol ul, ol ol {
  padding-left: 1.5em;
  margin-top: 0;
}
```

### ブランチ別テーマ切り替え

Amplify Gen2 時代に環境変数でテーマを切り替えていた実装パターンは次のとおり。

```typescript
// amplify/backend.ts
const themeName = process.env.MARP_THEME || 'border';
```

| 環境 | コマンド | テーマ |
|------|---------|--------|
| 現行ローカル | `npm run copy-themes` のあと `npm run dev` | `src/themes/` |
| 現行本番 | CDKD デプロイ時に `copy-themes` | 同上 |
| 旧 sandbox | `npx ampx sandbox`（`legacy/amplify`） | border |
| 旧本番 | Amplify Console の環境変数（`legacy/amplify`） | 環境変数で指定 |

フロントエンド側:
```typescript
// SlidePreview.tsx
import borderTheme from '../themes/border.css?raw';
import speeeTheme from '../themes/speee.css?raw';
import outputs from '../../amplify_outputs.json';

const themeName = outputs.custom?.themeName || 'border';
const themeMap = { border: borderTheme, speee: speeeTheme };
const currentTheme = themeMap[themeName] || borderTheme;

marp.themeSet.add(currentTheme);
```

---

## Marp Core（フロントエンド用）

### インストール
```bash
npm install @marp-team/marp-core
```

### ブラウザでのレンダリング
```typescript
import Marp from '@marp-team/marp-core';

const marp = new Marp();
const { html, css } = marp.render(markdown);

// SVG要素をそのまま抽出（DOM構造を維持）
const parser = new DOMParser();
const doc = parser.parseFromString(html, 'text/html');
const svgs = doc.querySelectorAll('svg[data-marpit-svg]');
```

### スライドプレビュー表示
```tsx
<style>{css}</style>
<div className="marpit w-full h-full [&>svg]:w-full [&>svg]:h-full">
  <div dangerouslySetInnerHTML={{ __html: svg.outerHTML }} />
</div>
```

注意点:
- `section` だけ抽出すると `div.marpit > svg > foreignObject > section` の構造が保たれず、CSS セレクタがマッチしない
- SVG 要素をそのまま使い、`div.marpit` でラップする
- SVG には width/height 属性がないため、CSS で `w-full h-full` を指定する

### スマホ対応（レスポンシブ）

Marp の SVG は固定サイズ（1280x720px）の `width` / `height` 属性を持っているため、スマホの狭い画面では見切れてしまう。

解決策として、SVG の属性を動的に変更してレスポンシブ対応する。

```typescript
// SlidePreview.tsx
const svgs = doc.querySelectorAll('svg[data-marpit-svg]');

return {
  slides: Array.from(svgs).map((svg, index) => {
    // SVGのwidth/height属性を100%に変更してレスポンシブ対応
    svg.setAttribute('width', '100%');
    svg.removeAttribute('height');
    svg.setAttribute('preserveAspectRatio', 'xMidYMid meet');
    return {
      index,
      html: svg.outerHTML,
    };
  }),
  css,
};
```

ポイント:
- `width` と `height` を `100%` に設定し、親要素にフィットさせる
- `preserveAspectRatio="xMidYMid meet"` を指定し、アスペクト比を維持したまま収める
- CSS の `!important` よりも SVG 属性の直接変更が確実

### Tailwind CSS との競合

#### invertクラスの競合
Marp の `class: invert` と Tailwind の `.invert` ユーティリティが競合する。

```css
/* src/index.css に追加 */
.marpit section.invert {
  filter: none !important;
}
```

これで Tailwind の `filter: invert(100%)` が無効になり、Marp のダークテーマが正しく表示される。

#### 箇条書き（リストスタイル）の競合
Tailwind CSS v4 の Preflight による CSS リセットで `list-style: none` が適用されるため、Marp スライド内の箇条書きビュレット（●○■）が消える。

ショートハンドの `list-style` ではなく、個別プロパティの `list-style-type` を使うこと。ショートハンドだと `list-style-position` も暗黙的にリセットされ、テーマ側の設定が上書きされる。

```css
/* src/index.css に追加 */
.marpit ul {
  list-style-type: disc !important;
}

.marpit ol {
  list-style-type: decimal !important;
}

/* ネストされたリストのスタイル */
.marpit ul ul,
.marpit ol ul {
  list-style-type: circle !important;
}

.marpit ul ul ul,
.marpit ol ul ul {
  list-style-type: square !important;
}
```

### Marp記法の注意点

#### `==ハイライト==` 記法は使用禁止
Marp の `==テキスト==` ハイライト記法は、日本語のカギカッコと組み合わせるとレンダリングが壊れる。

```markdown
<!-- NG: 正しく表示されない -->
==「重要」==

<!-- OK: 太字を使う -->
**「重要」**
```

システムプロンプトでも使用を禁止している。

### テーマCSS設計の注意点

#### CSS変数の副作用
lead クラスなどで `--color-foreground` などの CSS 変数を上書きすると、そのセクション内の全テキスト色が変わる。意図しない要素まで影響を受けるため、CSS 変数の変更範囲を意識すること。

#### 見出しのfont-weight設計
- タイトルスライドでは、タイトルの `h1` とサブタイトルの `h2` を別々にスタイリングすべきだ。`h1` だけを `font-weight: 900` の太字にし、`h2` は `font-weight: normal` にして視覚的な階層を作る
- `h2` などの HTML 見出しはブラウザのデフォルトで太字（`bold`）になる。太字にしたくない場合は `font-weight: normal` を明示的に指定する必要がある

#### テーマファイルの2箇所管理
テーマファイルは runtime 用の `agent/` とフロントエンド用の `src/themes/` の2箇所にある。`npm run copy-themes` で同期する運用のため、片方だけ編集すると不整合が起きる。

### 見出し（`##`）が1行に収まる文字数（2026-09-21 実測）

テーマごとに折り返し位置が違う。**最も狭い speee に合わせて全角21字（半角換算42）を上限**とし、
`output_slide` の `MAX_HEADING_DISPLAY_WIDTH` で検査している。

| テーマ | 1行に収まる上限 |
|---|---|
| speee | 全角21字（22字で折り返す） |
| border | 全角27字 |
| gradient | 全角29字 |
| beam | 全角30字以上 |

テーマ CSS の見出しサイズを変えたら測り直す。行間・字間・パディングも影響するため、CSS の `font-size` からの計算では外れる。実際にレンダリングして高さが倍になる位置を見る。

```bash
# 全角8〜30字の見出しを1枚ずつ並べた検体を作り、HTMLへ書き出す
marp probe.md --allow-local-files --theme agent/speee.css --html -o probe.html
# file:// はブラウザツールで操作できないので、HTTPで配ってから測る
python3 -m http.server 8899
```

ブラウザで次を実行すると、高さが倍になる位置、つまり折り返しの開始点が分かる。

```js
[...document.querySelectorAll('section h2')].map(h =>
  h.textContent.trim().length + ':' + Math.round(h.getBoundingClientRect().height)).join(' ')
```
