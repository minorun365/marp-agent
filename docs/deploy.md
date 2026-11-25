# デプロイの詳細

## スタック構成

CDK は次の6スタックに分かれています。差分を確認するときは、触ったつもりのないスタックが `No changes` のままかを見てください。

| スタック | 役割 |
|---|---|
| `PawapoFoundation` | ドメイン、証明書、シークレット、予算アラート |
| `PawapoAuthAccess` | 認証まわりのLambda実行ロールとログ |
| `PawapoAuth` | Cognitoユーザープールとクライアント |
| `PawapoWorkloadAccess` | AgentCore・Webの実行ロールとログ |
| `PawapoAgent` | AgentCore Runtime（エージェント本体） |
| `PawapoWeb` | CloudFront配信と共有スライド配信 |

## CDK context の全項目

`cdk.json` の `context` を書き換えます。指定しなかった任意の項目は、その機能ごと作られません。

| context | 要否 | 内容 |
|---|---|---|
| `appDomain` | 必須 | アプリを公開するドメイン |
| `previewDomain` | 任意 | 本番切替前の確認用ドメイン |
| `domainReady` | 任意 | `true` にすると `appDomain` を配信に割り当てます。証明書のDNS検証を通してから有効にしてください |
| `budgetEmail` | 任意 | 予算アラートの通知先メールアドレス |
| `monthlyBudgetUsd` | 任意 | 月額予算（既定は100ドル） |
| `googleClientId` | 任意 | Googleログインを使う場合のクライアントID |
| `cognitoDomainPrefix` | 任意 | Googleログインを使う場合は必須。Cognitoのホストドメイン接頭辞 |
| `oldUserPoolId` / `oldUserPoolClientId` / `oldMigrationRoleArn` | 任意 | 既存のCognitoからユーザーを引き継ぐ場合に3つセットで指定 |
| `oldGoogleCheckRoleArn` | 任意 | 引き継ぎ元でGoogleアカウントを照合する場合のロールARN |
| `cutoverWildcardDomain` | 任意 | 別環境から無停止で切り替える場合のワイルドカードドメイン |

新規に構築する場合に必須なのは `appDomain` で、移行用の context は旧環境を持っている場合のみ指定してください。

## ドメインと証明書

ドメインは `PawapoFoundation` が専用のホストゾーンを作るので、レジストラ側のネームサーバーをそこへ向けてください。ACM証明書はDNS検証なので、検証用のCNAMEを登録すると発行されます。

`cdk.json` の context を落としたまま実行すると、その機能のリソースが削除差分として出ます。必ず `infra:diff` で、変更したはずのないスタックが `No changes` になっていることを確認してからデプロイしてください。

## 本番デプロイの運用（AGENTS.md から移設）

### Git push と AWS デプロイは分ける

`main` への push は公開リポジトリの正本を更新するだけで、本番 AWS は自動では変わらない。本番への反映は CDKD を明示的に実行する。

旧 Amplify Gen2 の自己ホスト手順と `amplify.yml` は `legacy/amplify` ブランチに残してある。旧 Amplify アプリは切り戻し用に残し、`main` の自動ビルドは止めてある。

「直したはずの修正が消えている」と言われたら、`main` の履歴だけで否定しない。新基盤への移行期には `codex/pawapo-rearchitecture` のような作業ブランチから本番へ直接デプロイしていたことがあり、そこで入れた修正が `main` へマージされないまま残る。その後 `main` を正としてデプロイすると、本番だけ前の状態に巻き戻る。テストもビルドも通り、当時の対応レポートは「デプロイ完了」と書いてあるので気づけない。

```bash
git log <ブランチ> --not main --oneline     # main に入っていないコミットを洗う
git merge-base --is-ancestor <sha> HEAD     # 特定コミットが main にあるか
```

リポジトリの履歴より先に、共有くんの過去レポートを読むほうが速い場面がある。

テーマCSS（`agent/*.css` は `.gitignore` 対象のコピー）は、`npm run infra:synth` / `infra:diff` / `infra:dry-run` / `infra:deploy` が `copy-themes` を実行して配置する。手で `cdkd` を直接叩くときは、先に `npm run copy-themes` を実行する。忘れると、プレビューだけ直って書き出しが古いままになる。

本番へは `npm run infra:deploy` や素の `cdkd` を直接使わない。このCDKアプリは context の有無でリソースを作るかどうかが決まるため、1つでも落とすとGoogleログイン一式や予算アラートなどの既存リソースが削除差分として出る。本番デプロイはローカル専用の `deploy-prod` スキルのラッパー経由で行い、`diff` で「変更したはずのないスタックが No changes detected か」を先に確認する。

### デプロイの完了条件は「検査2本が通ること」

`Deployment completed successfully` は動作確認ではない。2026年8月には、デプロイが成功したのに利用者の経路が壊れている事故が3件続けて起きた。コンテナへのファイル同梱漏れで生成が約28時間全滅した件、移行元の世代漏れで423人がログインできなくなった件、リクエストヘッダーの許可漏れで利用統計が空になった件である。3件とも設定が落ちてもエラーや警告が出ない性質で、状態表示や HTTP 200、テストの成功では検知できなかった。

```bash
npm run prod:verify   # 構成：本番の実リソースを読み、期待値と突き合わせる
npm run prod:smoke    # 経路：ログイン→生成→識別記録→PDF書き出しを実際に通す
```

どちらかが落ちたらデプロイは完了していない。直すか切り戻すまで完了報告しない。

「落ちても無症状な設定」を新しく足したときは、`infra/scripts/verify-production.mjs` へ検査を1項目足すところまでを1セットにする。その設定が外れたときにエラーになるなら不要、何も起きないまま機能が欠けるなら必須と判断する。

`Deployment completed successfully` の下に、Dockerのpush失敗が隠れることがある。ECRの認証トークンは12時間で切れるため、切れた状態でデプロイすると、スタックのデプロイ自体は「成功」と表示されたままコンテナイメージだけが上がらない。しかも構成自体は正しく、古いイメージのまま Runtime が READY になっているので、`prod:verify` は13項目すべて合格してしまう。

```
✓ Deployment completed successfully
Error: 1 node(s) failed, 1 skipped:
  - asset-publish:PawapoAgent:docker:...: Docker push failed:
    error from registry: Your authorization token has expired.
```

成功表示ではなく終了コードで判定し、バックグラウンド実行なら通知の status を見る。この失敗が起きたら、ECRへログインし直してデプロイし直す。

```bash
aws ecr get-login-password --profile <本番profile> --region us-east-1 | docker login --username AWS --password-stdin <アカウントID>.dkr.ecr.us-east-1.amazonaws.com
```

検査2本のうち `prod:verify` だけでは検知できない。コード変更を伴うデプロイは `prod:smoke` まで通して初めて完了とする。

### 「生成が遅い」の原因は、ほぼ応答開始までの待ち（TTFT）

プロンプトの長さやスライドの分量を疑う前に、TTFT を測る。2026-08-22 に本番ログ24時間分、モデル呼び出し62回を集計したところ、総所要1,304秒のうち1,088秒（83%）が「最初の1トークンが返るまでの待ち」だった。出力が10トークンしかない回で46.7秒、117トークンで93.1秒待っており、待ち時間は生成量とまったく相関しない。最長は101.5秒だった。

```bash
# aws/spans ロググループの chat スパンに gen_ai.server.time_to_first_token（ミリ秒）がある
aws logs start-query --log-group-name 'aws/spans' \
  --query-string 'fields @timestamp, @message | filter @message like /time_to_first_token/'
```

したがって、プロンプトを削ったり出力を短くしたりしても短縮につながらない。有効なのはモデルを呼ぶ回数を減らすことだけで、1回減らせば期待値で17.5秒、悪ければ100秒の短縮になる。とくに `output_slide` の検証で差し戻すとスライド全文をもう一度書かせることになるため、1往復分の待ち時間が丸ごと増える。

- 体裁だけの違反（`COSMETIC_VIOLATION_TYPES`＝太字の使いすぎ・同じ型の連続・中タイトルの枚数）は差し戻さず `_repair_slides_mechanically` で処理する。はみ出し・総枚数・英語のまま出た場合・根拠の不足は従来どおり差し戻す
- 差し戻した理由は `[INFO] Slide retry n/m (model=grok): <違反タイプ>` に出る。遅さを調べるときは真っ先にこれを見る
- 遅さを直前のコード変更のせいだと断定しない。同日に入れた薄いページ検知を原因だと考えたが、その前の時間帯のログでも同じだけ遅く、実際はモデル側のばらつきだった

利用状況の確認には `npm run prod:usage` を使う。旧 `check-app-stats/run.sh` は移行前専用なので使わない。

## 提供終了（2026-11-19）

本番は CDKD を通さず、AWS を直接変更して閉じました。**CDKD の状態ファイルは閉じる前の構成のままなので、`infra:deploy` を実行するとバックエンドが戻ります。** 再開しない限りデプロイしないでください。

| 対象 | 変えたこと |
|---|---|
| CloudFront | 既定の振り分けを共有スライドのバケットへ向け、CloudFront Function `pawapo-closed-page` で `slides/` 以外の全パスを `_closed/index.html`（ロゴ・OGP画像・robots.txt は `_closed/` の同名ファイル）へ書き換える。`runtime-config.json` の振り分けと Lambda のオリジンは外した |
| 案内ページ | `closed/` の中身を共有スライドのバケットの `_closed/` へ置いた（ロゴ・OGP画像・robots.txt は `public/` の写し） |
| AgentCore Runtime | 削除した（コードはこのリポジトリと ECR に残る） |
| Lambda | 画面配信と Cognito まわりの4本を、予約同時実行数0で止めた |
| Cognito | ユーザーは残し、新規登録を止めて管理者だけがユーザーを作れる設定にした |
| Secrets Manager | Tavily の鍵を復元期間30日で削除予約した |

共有スライド（`slides/`）、Cognito のユーザー、S3 の各バケット、ECR のイメージは残しています。
