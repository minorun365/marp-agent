# 認証方式の設計

最終確認日: 2026年10月24日

パワポ作るマンのログインは **Google・パスキー・メールのワンタイムコード** の3つで、パスワードは使わない。Amazon Cognito User Pools を CDK で構築し、フロントエンドは `aws-amplify` の Auth クライアントでアプリ専用の画面を実装する。

## 結論

- パスワードは使わない。画面にパスワードの入力欄はなく、利用者向けの App Client にもパスワードの経路（`USER_PASSWORD_AUTH`・`USER_SRP_AUTH`）を開けない。ただし App Client の設定だけでは塞がらないため、下の「パスワードの経路の塞ぎ方」で対策している。
- メールで使う人は、ログインのたびにメールで届くコードで入る。新規登録もメールアドレスだけで、確認コードの入力がそのまま初回ログインになる。
- パスキーは任意の手段で、メールのコードでログインした人へ一度だけ案内する。
- Google ログインを併用する。Google の利用者にはパスキー登録を勧めない。
- 過去の User Pool からの段階移行の仕組みは 2026-10-23 に撤去しており、現在は持たない。2026-08-14 より前に登録し、それ以降ログインしていない人は登録し直しになる。

## 利用者ごとの動線

| 利用者 | 最初の操作 | 次回以降 |
|---|---|---|
| メールを使う人 | メールアドレスだけで登録し、確認コードを入れるとそのままログイン | メールのコード。パスキーを登録すれば顔認証・指紋認証 |
| Google を使う人 | Google で登録とログインを同時に完了 | Google |

## ログイン画面

1画面目は「Googleで続ける」と、メールアドレス入力および「メールで続ける」の2択にしている。メールの次の画面では「パスキーでログイン」と「メールにコードを送る」を常に並べる。第三者へアカウントの状態を知らせないため、パスキーの登録の有無で画面は出し分けない。存在しないアドレスでも Cognito の `preventUserExistenceErrors` により同じ応答が返るので、コードが届かない人への案内はコード入力の画面に置く。

## メール送信

Cognito の標準メール送信（`EmailSendingAccount: COGNITO_DEFAULT`）を使う。AWS アカウントあたり1日50通が上限で、ログインのたびにメールが1通届く。

公式ドキュメントの[メール設定](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-email.html)にある表の注記には、メールのワンタイムコードに「Essentials プラン以上と Amazon SES のメール設定」が必要だと書かれている。本番はこの要件を満たしていないが、2026年10月24日に次の2点を確認したところ、標準送信のままでも動いていた。

- 本番の User Pool は `COGNITO_DEFAULT` のまま、`AllowedFirstAuthFactors` に `EMAIL_OTP` が入っている。Cognito はこの組み合わせを拒否しない。
- CloudTrail に、2026年10月23日のメールのコードによるログイン（`RespondToAuthChallenge` の `EMAIL_OTP`）が3件あり、いずれもエラーなく完了している。

ドキュメントと実際の挙動が食い違っているため、AWS が要件どおりに制限をかければメールのコードだけが止まる。メールでログインできないという報告が来たら、まずここを疑う。その場合や、ログイン回数が1日50通に近づいたときは、SES の本番利用申請をして `DEVELOPER` での送信へ切り替える。

文面は、カスタムメッセージの Lambda トリガー `infra/lambda/auth/custom-message` で日本語にしている。新規登録の確認コード `CustomMessage_SignUp` と、ログインのコード `CustomMessage_Authentication` の両方がこのトリガーを通る。

## パスワードの経路の塞ぎ方

選択型の `USER_AUTH` では、App Client の `ExplicitAuthFlows` に関係なく、User Pool の `AllowedFirstAuthFactors` にある方式を選べる。`PASSWORD` は外せないため、パスワードを持つ利用者は API を直接呼べばパスワードだけでログインできる。この挙動は 2026年10月24日にテスト用ユーザーで再現した。次の2つで経路を塞いでいる。

- アカウント回復を管理者のみの `admin_only` にし、利用者がパスワードを作り直す `ForgotPassword` を閉じる。構成の検査 `prod:verify` でこの設定を確認している。
- 2026年10月24日に、それまでメールで登録していた利用者110人のパスワードを、誰も知らないランダムな値へ置き換えた。以降の新規登録ではパスワードを作らない。

本番の検査用ユーザーだけは、`ADMIN_USER_PASSWORD_AUTH` で使うためにパスワードを持っている。未確認（`UNCONFIRMED`）のまま残っている利用者のパスワードは置き換えていない。

## Google ユーザーとの統合

Cognito は、メールアドレスが同じでもメールの利用者と Google の利用者を自動で統合しない。preSignUp トリガーの `infra/lambda/auth/google-link` を使い、確認済みメールアドレスが一致する既存のプロフィールへ `AdminLinkProviderForUser` でリンクする。

## 実装条件

- パスキーとメールのコードを使うため、Cognito User Pool は Essentials プラン以上にする。
- `AllowedFirstAuthFactors` は `PASSWORD`・`EMAIL_OTP`・`WEB_AUTHN` にする。`PASSWORD` は Cognito の仕様で外せず、CDK でも `PasswordAuthenticationCannotDisabled` で止まる。
- アカウント回復は `admin_only`（CDK の `AccountRecovery.NONE`）にする。
- App Client の認証フローは、利用者向けの選択型 `USER_AUTH` と、本番の検査用で AWS の認証情報が要る `ADMIN_USER_PASSWORD_AUTH` の2つにする。
- パスキーの Relying Party ID は本番ドメイン `pawapo.minoruonda.com` に固定する。
- AgentCore Runtime へ渡すのは Cognito のアクセストークンとする。

## 将来もう一度 User Pool を移す場合

- パスキー認証情報はエクスポートできないため、新しい User Pool で再登録が必要になる。
- メールの利用者は、メールアドレスだけを新しい User Pool へ取り込めば、そのままメールのコードで入れる。取り込んだ利用者も、パスワードを作らずにコードでログインできる。
- Google の認証情報は Google 側にあるため、新しいリダイレクト URL を設定すれば再ログインできる。
- Cognito の `sub` は変わる。スライド履歴、契約、利用枠など永続データを持つ時点で、Cognito とは別の固定利用者 ID を導入する。

## 公式資料

- [Cognito の認証フロー（パスワードなしのサインイン・パスキー）](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-authentication-flow-methods.html)
- [サインアップ時のパスワードの省略](https://docs.aws.amazon.com/cognito/latest/developerguide/signing-up-users-in-your-app.html)
- [Cognito のメール設定と標準送信上限](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-email.html)
- [カスタムメッセージの Lambda トリガー](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-lambda-custom-message.html)
- [Amplify のパスキー管理](https://docs.amplify.aws/react/build-a-backend/auth/manage-users/manage-webauthn-credentials/)
- [Cognito のフェデレーションユーザー統合](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-identity-federation-consolidate-users.html)
