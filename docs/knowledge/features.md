# 機能実装（API・シェア・共有）

現行のローカル起動は `npm run dev:ui` / `npm run dev` で行う。共有スライドは `infra/` の Web スタックから配信する。下記の Amplify Gen2 カスタムリソース追加は旧手順で、自己ホスト版は [`legacy/amplify`](https://github.com/minorun365/marp-agent/tree/legacy/amplify) にある。

## API接続実装

### 概要
React のフロントエンドから AgentCore のエンドポイントを呼び出す。

### AgentCore呼び出しAPI仕様

#### エンドポイントURL形式（重要）

```
POST https://bedrock-agentcore.{region}.amazonaws.com/runtimes/{URLエンコードされたARN}/invocations?qualifier={endpointName}
```

ARN は必ず `encodeURIComponent()` で完全に URL エンコードする必要がある。

```typescript
// 正しい例
const runtimeArn = "arn:aws:bedrock-agentcore:us-east-1:123456789012:runtime/my_agent";
const encodedArn = encodeURIComponent(runtimeArn);
const url = `https://bedrock-agentcore.${region}.amazonaws.com/runtimes/${encodedArn}/invocations?qualifier=${endpointName}`;

// 結果: /runtimes/arn%3Aaws%3Abedrock-agentcore%3Aus-east-1%3A123456789012%3Aruntime%2Fmy_agent/invocations?qualifier=my_endpoint
```

#### 過去に試したNG例
| URL形式 | エラー |
|---------|--------|
| `/runtimes/{runtimeId}/invoke` | 404 |
| `/runtimes/{runtimeId}/invocations` | 400 (accountID required) |
| `/accounts/{accountId}/runtimes/{runtimeId}/invocations` | 404 (UnknownOperation) |
| `/runtimes/{encodedArn}/invocations` （ARNエンコードなし） | 404 |

#### ヘッダー
```
Authorization: Bearer {cognitoIdToken}
Content-Type: application/json
Accept: text/event-stream
```

#### リクエストボディ
```json
{
  "prompt": "ユーザーの入力",
  "markdown": "現在のスライド（編集時）",
  "model_type": "grok"
}
```

`model_type` に指定できる有効な値はデフォルトの `grok` のみで、無効な値や設定だけ残している `kimi` / `sonnet` / `glm` / `sol` を指定すると `grok` へフォールバックする。

#### 認証問題の解決

Cognito 認証時に `Claim 'client_id' value mismatch with configuration.` エラーが発生する。

根本原因は、IDトークンとアクセストークンにおけるクレーム構造の違いにある。

| トークン種別 | クライアントIDの格納先 |
|-------------|---------------------|
| IDトークン | `aud` クレーム |
| アクセストークン | `client_id` クレーム |

AgentCore Runtime の JWT 認証（`usingJWT` の `allowedClients`）は `client_id` クレームを検証するため、**アクセストークン**を使う必要がある。

解決策は次の通り。

```typescript
// useAgentCore.ts
// NG: IDトークン
const idToken = session.tokens?.idToken?.toString();

// OK: アクセストークン
const accessToken = session.tokens?.accessToken?.toString();
```

AWS 公式ドキュメントにも次の記述がある。
> Amazon Cognito renders the same value in the access token `client_id` claim as the ID token `aud` claim.

---

## 参考資料PDFアップロード

### 概要

チャット入力欄の📎ボタンから PDF を添付し、その内容を参考にスライドを生成する。

### データフロー

```
[ChatInput 📎] → File API → Base64変換 → JSON body に含めてPOST
                                              ↓
[AgentCore Runtime] → Base64デコード → /tmp保存 → pdfplumber テキスト抽出
                                              ↓
                   抽出テキストをプロンプトに付加 → 通常のスライド生成フロー
```

### 制約

| 項目 | 値 |
|------|-----|
| 対応形式 | PDF のみ（Phase 1） |
| ファイルサイズ上限 | 10MB |
| テキスト抽出上限 | 50,000文字 |
| ファイル数 | 1ファイル |
| ストレージ | エフェメラル（/tmp、処理後削除） |

### 計画書

詳細な実装計画は `docs/temp/upload.md` に記載している。Word や画像、複数ファイルに対応する Phase 2 は今後の拡張予定だ。

---

## Twitter/X シェア機能

### Web Intent URL形式（重要）

ツイート URL を生成する際は、Twitter Web Intent 形式を使う。

```python
# OK: Web Intent形式（textパラメータが確実に反映される）
url = f"https://twitter.com/intent/tweet?text={encoded_text}"

# NG: compose/post形式（textパラメータが無視されることがある）
url = f"https://x.com/compose/post?text={encoded_text}"
```

`compose/post` は X の Web UI へ直接アクセスするための URL であり、`text` パラメータが無視されることがある。一方、`intent/tweet` はシェアボタン用に設計された公式の URL 形式で、パラメータが確実に処理される。

### URLエンコード

日本語やハッシュタグを含むツイート本文は `urllib.parse.quote()` でエンコードする。

```python
import urllib.parse
encoded_text = urllib.parse.quote(tweet_text, safe='')
```

URL パラメータ内では `#` もエンコードする必要があるため、`safe=''` を指定する。

---

## お知らせバナーの追加

チャット画面にシステムからのお知らせを表示するための手順をまとめる。

### 実装場所

`src/components/Chat/index.tsx` のメッセージ一覧の先頭に追加する。

```tsx
{/* メッセージ一覧 */}
<div className="flex-1 overflow-y-auto px-6 py-4">
  <div className="max-w-3xl mx-auto space-y-4">
  {/* 一時的なお知らせバナー（不要になったら削除） */}
  <div className="bg-blue-50 border border-blue-200 rounded-lg px-4 py-3 text-blue-700 text-sm">
    お知らせ内容をここに記載
  </div>
  {/* 以下、既存のメッセージ表示 */}
```

### バナーの種類

| 種類 | 背景色 | ボーダー | テキスト | アイコン | 用途 |
|------|--------|---------|----------|---------|------|
| 情報（青） | `bg-blue-50` | `border-blue-200` | `text-blue-700` | - | 復旧報告、お知らせ |
| 警告（黄） | `bg-yellow-50` | `border-yellow-200` | `text-yellow-800` | ⚠️ | 障害発生中、メンテナンス予告 |
| エラー（赤） | `bg-red-50` | `border-red-200` | `text-red-700` | ❌ | 重大な障害 |
| 成功（緑） | `bg-green-50` | `border-green-200` | `text-green-700` | ✅ | 新機能リリース |

### 運用手順

1. `src/components/Chat.tsx` にバナーを追加する
2. コミットし、main と必要な KAG 社内版へ反映する
3. 不要になったらバナーを削除して push する

---

## ローカル開発（認証スキップ）

フロントエンドのデザインを確認するときは、認証をスキップしてモックモードで起動できる。

### 起動方法

```bash
VITE_USE_MOCK=true npm run dev
```

### 実装

```typescript
// src/main.tsx
const useMock = import.meta.env.VITE_USE_MOCK === 'true';

if (useMock) {
  // Amplify設定をスキップしてモックアプリを表示
  root.render(<MockApp />);
} else {
  // 通常の認証付きアプリを起動
  Amplify.configure(outputs);
  root.render(<AuthenticatedApp />);
}
```

```typescript
// src/App.tsx
// モックモードの場合はAuthenticatorをスキップ
if (useMock) {
  return <MainApp signOut={() => {}} />;
}
```

---

## スライド共有機能（S3 + CloudFront）

### 公開URL方式の比較

| 方式 | メリット | デメリット |
|------|---------|-----------|
| S3署名付きURL | インフラがシンプル | URLが長い（500-1000文字）、Lambda経由では有効期限に制限あり |
| CloudFront + S3 OAC | URLが短い、キャッシュで高速 | インフラが増える（CloudFront） |
| リダイレクト方式 | URLが最短 | 毎回Lambda呼び出しが発生 |

### S3署名付きURLの有効期限について

| 生成方法 | 最大有効期限 |
|---------|-------------|
| AWS CLI / SDK | 7日間 |
| AWSコンソール | 12時間 |
| Lambda実行ロール（一時認証情報）| セッション有効期限に依存（1-12時間） |

Lambda/AgentCore から署名付き URL を生成する場合でも、SDK を使えば 7 日間有効にできる。

参考: [AWS re:Post - S3 Presigned URL Limitations](https://repost.aws/questions/QUxaEYVXbVREamltPSmKRotg/s3-presignedurl-limitations)

### Amplify Gen2でのカスタムリソース追加（旧）

Amplify Gen2 では `defineStorage` で S3 をネイティブに作成できたが、CloudFront 連携はカスタム CDK の方が柔軟だった。現行の共有配信は `infra/lib/web-stack.ts` にある。

```typescript
// amplify/backend.ts
import { SharedSlidesConstruct } from './storage/resource';

// カスタムスタックを作成
const sharedSlidesStack = backend.createStack('SharedSlidesStack');
const sharedSlides = new SharedSlidesConstruct(sharedSlidesStack, 'SharedSlides', {
  publicDomainName: process.env.SHARED_SLIDES_PUBLIC_DOMAIN,
  certificateArn: process.env.SHARED_SLIDES_CERTIFICATE_ARN,
});

// フロントエンドに出力
backend.addOutput({
  custom: {
    sharedSlidesDistributionDomain: sharedSlides.distribution.distributionDomainName,
    sharedSlidesPublicDomain: sharedSlides.publicDomainName,
  },
});
```

参考: [Amplify Gen2 Custom Resources](https://docs.amplify.aws/react/build-a-backend/add-aws-services/custom-resources/)

### CloudFront OAC（Origin Access Control）

S3 バケットを直接公開せず、CloudFront 経由でのみアクセスを許可する。

```typescript
import * as cloudfront from 'aws-cdk-lib/aws-cloudfront';
import * as origins from 'aws-cdk-lib/aws-cloudfront-origins';

const distribution = new cloudfront.Distribution(this, 'Distribution', {
  defaultBehavior: {
    // OAC経由でS3にアクセス（バケットポリシー自動設定）
    origin: origins.S3BucketOrigin.withOriginAccessControl(bucket),
    viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
  },
});
```

### OGP対応（Twitterサムネイル表示）

共有 URL を Twitter でシェアした際にサムネイル画像を表示するには、OGP メタタグとサムネイル画像が必要になる。

#### サムネイル生成（Marp CLI）

```bash
# 1枚目のスライドをPNG画像として出力
marp slide.md --image png -o slide.png
# → slide.001.png が生成される
```

#### OGPメタタグ

```html
<meta property="og:title" content="スライドタイトル">
<meta property="og:type" content="website">
<meta property="og:url" content="https://slides.example.com/{id}/index.html">
<meta property="og:image" content="https://slides.example.com/{id}/thumbnail.png">
<meta name="twitter:card" content="summary_large_image">
```

### 独自ドメイン運用メモ

共有 URL を独自ドメイン化する場合は、ユーザーに見せるホスト名と実際の配信用 CloudFront ドメインを分けて扱う。

| 用途 | 例 | 使いどころ |
|------|----|------------|
| 公開URL / OGP 用ドメイン | `slides.example.com` | ユーザーに見せるURL、`og:url`、`og:image` |
| 配信用 CloudFront ドメイン | `dxxxxxxxxxxxx.cloudfront.net` | Route53 Alias の向き先、CloudFront 実体 |

実装上は `SHARED_SLIDES_PUBLIC_DOMAIN` を優先し、未設定のときだけ `distributionDomainName` にフォールバックさせると安全だ。

### Amplify 環境での切り替え手順

1. 移行先環境の AWS アカウントで、公開ドメイン用の ACM 証明書を `us-east-1` に発行する
2. Route53 hosted zone 側で ACM の DNS 検証 CNAME を追加し、証明書が `ISSUED` になるまで待つ
3. 移行先ブランチに `SHARED_SLIDES_PUBLIC_DOMAIN` と `SHARED_SLIDES_CERTIFICATE_ARN` を設定する
4. 既に同じ独自ドメインを持っている旧環境からその設定を外す
5. 旧環境を再デプロイして CloudFront の alternate domain name を解放する
6. 移行先環境を再デプロイして独自ドメインを取得する
7. Route53 の `A` / `AAAA` Alias を移行先の `sharedSlidesDistributionDomain` に切り替える
8. `customOutputs.sharedSlidesPublicDomain` と CloudFront の Alias / ViewerCertificate を確認する
9. 既知の共有スライド URL があれば HTTP 200 を確認する。ルートや存在しないパスは S3/CloudFront の 403 になることがあるため、TLS と CloudFront 到達確認として扱う

### 重要な制約

- CloudFront の alternate domain name は同時に 1 つの distribution にしか付けられない
- Amplify のブランチ環境変数は branch ごとに独立しており、別 branch に入れた値は自動反映されない
- 共有 URL 生成だけ直しても、Route53 が旧 distribution を向いていると実際の公開先は切り替わらない
- OGP 用の `og:url` と `og:image` も公開ドメインに寄せないと、SNS 上では CloudFront の生 URL が残る

### クロスアカウント構成の注意

- CloudFront で使う ACM 証明書は distribution と同じ AWS アカウント、かつ `us-east-1` に置く
- 別アカウントへ移行する場合、移行元アカウントの ACM 証明書 ARN は使い回せない
- Route53 hosted zone が別アカウントでも、DNS 検証レコードと Alias レコードは hosted zone 側アカウントで追加すればよい
- 公開ドキュメントには実際の AWS Account ID、証明書 ARN、Distribution ID、Hosted Zone ID を書かない
