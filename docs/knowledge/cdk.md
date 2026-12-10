# AgentCore CDK・Hotswap・デプロイ

> 現行では、本番とローカルのインフラ操作を `infra/` の CDKD で扱い、`npm run infra:synth` / `infra:diff` / `infra:dry-run` を使う。Git push では AWS は変わらない。以下の Amplify sandbox / Amplify Console の記述は Gen2 時代の知見で、自己ホストは [`legacy/amplify`](https://github.com/minorun365/marp-agent/tree/legacy/amplify) にある。

## AgentCore Runtime CDK（TypeScript）

### パッケージ
```bash
npm install @aws-cdk/aws-bedrock-agentcore-alpha
```

### Runtime定義
```typescript
import * as agentcore from '@aws-cdk/aws-bedrock-agentcore-alpha';
import * as path from 'path';

// ローカルDockerイメージからビルド（ARM64必須）
const artifact = agentcore.AgentRuntimeArtifact.fromAsset(
  path.join(__dirname, 'agent/runtime')
);

const runtime = new agentcore.Runtime(stack, 'MarpAgent', {
  runtimeName: 'marp-agent',
  agentRuntimeArtifact: artifact,
});

// エンドポイントはDEFAULTを使用（addEndpoint不要）
// runtime.addEndpoint() を呼ぶと不要なエンドポイントが増えるため注意
```

### Runtimeクラスのプロパティ
| プロパティ | 説明 |
|-----------|------|
| `agentRuntimeArn` | Runtime ARN |
| `agentRuntimeId` | Runtime ID |
| `agentRuntimeName` | Runtime名 |
| `role` | IAMロール |

alpha版の注意点として、`runtimeArn` や `invokeUrl` は存在しない。

### RuntimeEndpointクラスのプロパティ
| プロパティ | 説明 |
|-----------|------|
| `agentRuntimeEndpointArn` | Endpoint ARN |
| `endpointName` | Endpoint名 |
| `agentRuntimeArn` | 親RuntimeのARN |

### Cognito認証統合
```typescript
authorizerConfiguration: agentcore.RuntimeAuthorizerConfiguration.usingCognito(
  userPool,
  [userPoolClient]
)
```

### Bedrockモデル権限付与
```typescript
// モデル呼び出し権限
runtime.addToRolePolicy(new iam.PolicyStatement({
  actions: [
    'bedrock:InvokeModel',
    'bedrock:InvokeModelWithResponseStream',
  ],
  resources: [
    'arn:aws:bedrock:*::foundation-model/*',      // 基盤モデル
    'arn:aws:bedrock:*:*:inference-profile/*',    // 推論プロファイル（クロスリージョン推論）
  ],
}));

// Bedrock Mantle Responses API（GPT-5.6 Sol）
runtime.addToRolePolicy(new iam.PolicyStatement({
  actions: [
    'bedrock-mantle:CallWithBearerToken',
    'bedrock-mantle:CreateInference',
    'bedrock-mantle:GetProject',
    'bedrock-mantle:ListProjects',
    'bedrock-mantle:ListTagsForResources',
  ],
  resources: ['*'],
}));

// Marketplaceサブスクリプション権限（新モデル初回利用時に必要）
runtime.addToRolePolicy(new iam.PolicyStatement({
  actions: [
    'aws-marketplace:Subscribe',
    'aws-marketplace:ViewSubscriptions',
  ],
  resources: ['*'],
}));
```

クロスリージョン推論（`us.`/`jp.` 等のプレフィックス付きモデルID）を使う場合は、`inference-profile/*` リソースへの権限も必要になる。`foundation-model/*` だけでは `AccessDeniedException` が発生する。

`bedrock-mantle` endpointは別系統で、`bedrock-runtime` とはIAMアクションもクォータも異なる。GPT-5.6 Solは `OpenAIResponsesModel` からMantleへ接続し、実行ロールをもとに短期トークンを生成する。短期Bearerトークンで呼び出すため、`bedrock-mantle:CallWithBearerToken` も必要になる。OpenAI APIキーやSecrets Managerは不要だ。

### Marketplaceサブスクリプションの仕組み（2025年10月〜）

2025年10月以降、Bedrockモデルはデフォルトで自動有効化されたが、新しいClaudeモデルを初めてAPIから呼び出すと裏側でMarketplaceサブスクリプションが自動作成される。

- `aws-marketplace:Subscribe` 権限がないと `AccessDeniedException: API Model access is denied by Marketplace subscription` が発生する
- 一度アカウントでサブスクライブされれば、以降はMarketplace権限なしで呼び出せる
- Product IDによる条件付き制限もできるが、新モデルごとにIDを追加する運用コストがかかるためワイルドカードを推奨する

### Amplify Gen2との統合
```typescript
// amplify/backend.ts
const backend = defineBackend({ auth });
const stack = backend.createStack('AgentCoreStack');

// Amplifyの認証リソースを参照
const userPool = backend.auth.resources.userPool;
const userPoolClient = backend.auth.resources.userPoolClient;
```

---

## CDK Hotswap × AgentCore Runtime

### 概要
- 2025/1/24に CDK hotswap が Bedrock AgentCore Runtime に対応した
- k.goto さん（@365_step_tech）が実装と調査を行った

### 参考リンク
- [CDK Hotswap × AgentCore Runtime](https://go-to-k.hatenablog.com/entry/cdk-hotswap-bedrock-agentcore-runtime)

### 対応状況（2026/1時点）

| 項目 | 状況 |
|------|------|
| CDK hotswap | AgentCore Runtime 対応済み（v1.14.0〜） |
| Amplify toolkit-lib | まだ対応バージョン（1.14.0）へ更新されていない |
| ECRソースのバグ | AWS SDK（smithy/core）のリグレッション。近々自動で修正される見込み |
| Amplify Console | Docker build 未サポート |

### Amplify との組み合わせ

#### sandbox 環境
- `AgentRuntimeArtifact.fromAsset` でローカルビルドできる
- Mac ARM64 でビルドできるなら `deploy-time-build` は不要
- Amplify の toolkit-lib が更新されれば hotswap も使える

#### sandbox起動時の環境変数読み込み

`backend.ts` に `import 'dotenv/config'` を追加しても、Amplify sandbox の内部実行環境では `.env` が正しく読み込まれないことがある。

推測ではあるが、Amplify sandbox が TypeScript をトランスパイルして実行する際のカレントディレクトリが、`dotenv` の想定するプロジェクトルートと異なっている可能性がある。

確実に動かすには、シェル環境変数として明示的に設定してから起動する。

```bash
export TAVILY_API_KEY=$(grep TAVILY_API_KEY .env | cut -d= -f2) && npx ampx sandbox
```

package.json にスクリプトとして登録しておく方法を推奨する。

```json
{
  "scripts": {
    "sandbox": "export $(grep -v '^#' .env | xargs) && npx ampx sandbox"
  }
}
```

これで `npm run sandbox` だけで環境変数を読み込んで起動できる。

| 部分 | 説明 |
|------|------|
| `grep -v '^#' .env` | .env からコメント行を除外 |
| `xargs` | 各行を `KEY=value` 形式でスペース区切りに変換 |
| `export $(...)` | 全部まとめてexport |

この方法なら、`.env` に変数を追加しても package.json を変更せずに済む。

identifierを指定する場合は `npm run sandbox -- --identifier todo10` とする。

### sandboxのブランチ名自動設定

git worktreeで複数ブランチを並行開発する際、サンドボックスの識別子を手動で指定するのを忘れがちだ。`npm run sandbox` で自動的にブランチ名を取得して識別子に設定する。

#### package.json スクリプト

```json
{
  "scripts": {
    "sandbox": "export $(grep -v '^#' .env | xargs) && BRANCH=$(git branch --show-current | tr '/' '-') && npx ampx sandbox --identifier \"sb-${BRANCH}\""
  }
}
```

| 部分 | 説明 |
|------|------|
| `git branch --show-current` | 現在のブランチ名を取得 |
| `tr '/' '-'` | `feature/xxx` → `feature-xxx` に変換（識別子にスラッシュは使えない） |
| `--identifier "sb-${BRANCH}"` | `sb-`（sandbox）プレフィックスとブランチ名を組み合わせて識別子を設定 |

#### 本番環境とのバッティング回避

| 環境 | 命名規則 | 例 |
|------|----------|-----|
| 本番 Amplify | ブランチ名そのまま | `main`, `feature-xxx` |
| サンドボックス | `sb-` プレフィックス付き | `sb-main`, `sb-feature-xxx` |

これでCloudFormationスタック名やリソース名が衝突しない。

#### 使用例

```bash
# main ブランチで実行 → sb-main で起動
npm run sandbox

# feature/new-ui ブランチで実行 → sb-feature-new-ui で起動
npm run sandbox

# 追加の引数も渡せる
npm run sandbox -- --no-open
```

### identifierとRuntime名の連携（二重管理にならない）

「`--identifier` と `RUNTIME_SUFFIX` を同じ値で毎回揃える必要があるのでは？」という懸念があるが、二重管理にはならない。

AmplifyはCDKコンテキストに `amplify-backend-name` として identifier を設定しているため、backend.ts から直接取得できる。

```typescript
// amplify/backend.ts
const backendName = agentCoreStack.node.tryGetContext('amplify-backend-name') as string;
// Runtime名に使えない文字をサニタイズ（本番と同様）
nameSuffix = (backendName || 'dev').replace(/[^a-zA-Z0-9_]/g, '_');
```

| やること | 管理場所 |
|---------|---------|
| 環境変数（APIキー等） | `.env` → `npm run sandbox` で自動読込 |
| identifier | `--identifier` → CDKコンテキストで自動取得 |

参考: [aws-amplify/amplify-backend - CDKContextKey.ts](https://github.com/aws-amplify/amplify-backend/blob/main/packages/platform-core/src/cdk_context_key.ts)

シェル環境変数が動く仕組みは次の通り。
1. シェルで `export` した値は子プロセス（amplify sandbox）に自動で継承される
2. `dotenv/config` は既存の `process.env` を上書きしない
3. その結果、シェル環境変数が優先される

#### sandbox環境でDockerイメージがキャッシュされる問題

Dockerfileに新しいファイル（例: `border.css`）を追加しても、sandbox環境へ反映されないことがある。

HotswapはPythonコードの変更を検知するものの、Dockerイメージの再ビルドは自動で行わないのが原因だ。

解決するには、sandboxを完全に削除してから再起動する。

```bash
# sandbox削除（Dockerイメージも削除される）
npx ampx sandbox delete --yes

# 再起動（Dockerイメージが再ビルドされる）
npx ampx sandbox
```

#### sandbox環境で環境変数が反映されない問題

CloudFormationには環境変数（例: `TAVILY_API_KEY`）が正しく設定されているのに、コンテナ内では空文字になることがある。

確認するには、コンテナ内の環境変数を出力するデバッグコードを一時的に追加する。
```python
# 一時的なデバッグコード
debug_info = f"[DEBUG] TAVILY_API_KEY in env: {'TAVILY_API_KEY' in os.environ}, value: {os.environ.get('TAVILY_API_KEY', 'NOT_SET')[:15] if os.environ.get('TAVILY_API_KEY') else 'EMPTY'}"
```

原因は、AgentCore Hotswapが環境変数の変更を反映しない点にある。最初のデプロイ時に空だった値がそのまま使われ続ける。

上記と同じく、sandboxを完全に削除して再起動すれば解決する。

なお、`.env` ファイルと `dotenv/config` が正しく設定されていても、sandbox起動前に環境変数をエクスポートしていないと最初のデプロイで空になる可能性がある。

```bash
# 確実な方法: 環境変数を明示的にエクスポートしてからsandbox起動
export TAVILY_API_KEY=$(grep TAVILY_API_KEY .env | cut -d= -f2) && npx ampx sandbox
```

#### AgentCore Runtime重複エラー

次のようなエラーが発生する。
```
Resource of type 'AWS::BedrockAgentCore::Runtime' with identifier 'marp_agent_dev' already exists.
```

前回のsandboxで作成されたAgentCore Runtimeが削除されずに残っていることが原因だ。

CLIで該当するRuntimeを削除してから、sandboxを再起動する。

```bash
# 1. Runtime一覧を確認
aws bedrock-agentcore-control list-agent-runtimes --region us-east-1

# 2. 該当するRuntimeを削除
aws bedrock-agentcore-control delete-agent-runtime \
  --agent-runtime-id {runtimeId} \
  --region us-east-1

# 3. 削除完了を確認（DELETINGからDELETED）
aws bedrock-agentcore-control list-agent-runtimes --region us-east-1 \
  --query "agentRuntimes[?agentRuntimeName=='marp_agent_dev']"

# 4. sandbox起動
npx ampx sandbox
```

代替策として、別の識別子を指定してsandboxを起動する方法もある。
```bash
npx ampx sandbox --identifier kimi
```
これにより `marp_agent_kimi` として新規作成される。

#### Amplify で Hotswap を先行利用する方法（Workaround）

Amplify の公式アップデートを待たずに試す場合は、`package.json` の `overrides` を使う。

```json
{
  "overrides": {
    "@aws-cdk/toolkit-lib": "1.14.0",
    "@smithy/core": "^3.42.0"
  }
}
```

| パッケージ | バージョン | 理由 |
|-----------|-----------|------|
| `@aws-cdk/toolkit-lib` | `1.14.0` | AgentCore Hotswap 対応版 |
| `@smithy/core` | `^3.42.0` | cdkd（`@cdkd/cli`）が求める下限 |

正攻法ではないのでお試し用途にとどめ、Amplify の公式アップデートが来たら overrides を削除する。現行本番は CDKD なので、この Workaround は `legacy/amplify` 向けだ。

参考: [go-to-k/amplify-agentcore-cdk](https://github.com/go-to-k/amplify-agentcore-cdk)

#### 本番環境（Amplify Console・旧）
- Docker build が未サポートのため工夫が必要だった
- 現行本番は CDKD がコンテナイメージをビルドしており、Amplify Console は使わない

---

## deploy-time-build（本番環境ビルド）

### 概要

sandbox環境ではローカルでDockerビルドできるが、Amplify Console 時代の本番では CodeBuild でビルドする必要があった。`deploy-time-build` はそのときの手段だった。現行本番は CDKD がイメージをビルドする。

### 環境分岐

```typescript
// amplify/agent/resource.ts
const isSandbox = !branch || branch === 'sandbox';

const artifact = isSandbox
  ? agentcore.AgentRuntimeArtifact.fromAsset(runtimePath)  // ローカルビルド
  : agentcore.AgentRuntimeArtifact.fromAsset(runtimePath, {
      platform: ecr_assets.Platform.LINUX_ARM64,
      bundling: {
        // deploy-time-build でCodeBuildビルド
      },
    });
```

### ⚠️ コンテナイメージのタグ指定に関する重要な注意

**`tag: 'latest'` を指定すると、コード変更時にAgentCoreランタイムが更新されない。**

#### 問題の仕組み

1. コードをプッシュすると、ECRに新しいイメージが `latest` タグでプッシュされる
2. CDKがCloudFormationテンプレートを生成する
3. CloudFormationが「タグは同じ `latest` だから変更なし」と判断する
4. AgentCoreランタイムが更新されない

#### NG: 固定タグを使用

```typescript
containerImageBuild = new ContainerImageBuild(stack, 'ImageBuild', {
  directory: path.join(__dirname, 'runtime'),
  platform: Platform.LINUX_ARM64,
  tag: 'latest',  // ❌ CloudFormationが変更を検知できない
});
agentRuntimeArtifact = agentcore.AgentRuntimeArtifact.fromEcrRepository(
  containerImageBuild.repository,
  'latest'  // ❌ ハードコード
);
```

#### OK: タグを省略してassetHashを使用

```typescript
containerImageBuild = new ContainerImageBuild(stack, 'ImageBuild', {
  directory: path.join(__dirname, 'runtime'),
  platform: Platform.LINUX_ARM64,
  // tag を省略 → assetHashベースのタグが自動生成される
});
// 古いイメージを自動削除（直近5件を保持）
containerImageBuild.repository.addLifecycleRule({
  description: 'Keep last 5 images',
  maxImageCount: 5,
  rulePriority: 1,
});
agentRuntimeArtifact = agentcore.AgentRuntimeArtifact.fromEcrRepository(
  containerImageBuild.repository,
  containerImageBuild.imageTag,  // ✅ 動的なタグ
);
```

#### 比較表

| 項目 | `tag: 'latest'` | タグ省略（推奨） |
|------|-----------------|-----------------|
| デプロイ時の更新 | ❌ 反映されないことがある | ✅ 常に反映される |
| ECRイメージ数 | 1つのみ | 蓄積（Lifecycle Policyが必要） |
| ロールバック | ❌ 不可 | ✅ 可能 |

## Web Lambda（PawapoWeb）のイメージが毎回作り直される問題

`WebFunction` は `lambda.DockerImageCode.fromImageAsset()` でリポジトリのルート全体をビルドコンテキストにしている。CDKはコンテキストに含まれるファイル群のフィンガープリントをそのままアセットハッシュにするため、**イメージの中身に関係ないファイルでも、除外していなければ変更のたびにハッシュが変わってLambdaが置換される**。

2026-08-15、`infra/lib/` のTypeScriptを1行変えただけでPawapoWebだけがハッシュ変化することを実測し、`.dockerignore` へ `infra/bin` `infra/lib` `infra/scripts` `tmp` を追加して解消した。

### 除外リストは2か所にある。片方だけ足さない

CDKの `image-asset.js` は、ソースディレクトリの `.dockerignore` を読んで `exclude` プロパティと**マージしてから**フィンガープリントを計算する。

```js
exclude = [...dockerignoreの各行, ...props.exclude, '!.dockerignore']
```

つまり次の2か所はどちらへ書いても効くが、現状は内容がずれている。除外を足すときは両方を見る。

| 場所 | 現在の中身 |
|------|-----------|
| `.dockerignore` | `.git` `.github` `.agents` `.claude` `.codex` `cdk.out` `dist` `node_modules` `coverage` `.env*` `amplify_outputs.json` `docs` `tests` `tmp` `infra/bin` `infra/lib` `infra/scripts` |
| `infra/lib/web-stack.ts` のインライン `exclude` | `.git` `.github` `.agents` `.claude` `.codex` `node_modules` `cdk.out` `dist` `docs` `infra/scripts` `tests` `amplify/agent/runtime/.venv` `**/__pycache__` |

- **`infra/web/` は除外しない。** Dockerfileが `COPY infra/web/server.mjs` するので、`infra` をディレクトリごと除外すると壊れる
- **`.dockerignore` にコメント行（`#` 始まり）を書かない。** `ignoreMode: IgnoreMode.GLOB` を指定しているため、CDK側は各行をminimatchのパターンとして解釈する

### 除外の効果を検証する手順

`npx cdkd synth` を回して `cdk.out/PawapoWeb.assets.json` の `dockerImages` のキー（アセットハッシュ）を比べる。Dockerの実ビルドは走らないので速い。

```bash
npx cdkd synth >/dev/null 2>&1
python3 -c "import json;print(list(json.load(open('cdk.out/PawapoWeb.assets.json'))['dockerImages'].keys())[0])"
```

除外を足した直後は1回だけハッシュが変わる（コンテキストの中身が変わるため。この再ビルドは避けられない）。その後に対象ファイルを触ってハッシュが動かなければ成功。**除外しすぎていないかの逆方向テスト**（`src/` を触ってハッシュが変わること）も併せて確認する。

### 参考

- [deploy-time-build](https://github.com/tmokmss/deploy-time-build)
