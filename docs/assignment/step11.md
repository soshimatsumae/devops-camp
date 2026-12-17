# Step11 課題提出: CI/CDパイプライン

Step11の課題ページ([final-challenge/app/step11](https://devopscamp.reheartcloud.com/final-challenge/app/step11/assignment))に沿って、Step3の静的解析・自動テスト、Step9のコンテナ、Step10のECSへのデプロイを、GitHub Actionsでつなげて自動化する。任意課題のうち、Blue/Greenデプロイに取り組んだ(ブランチ保護は行っていない)。

## 1. 概要

コードを`main`ブランチにpushすると、静的解析・自動テスト・イメージのビルドとECRへのpush・ECSへのデプロイ・公開URLの疎通確認が、順番に自動で動く。バックエンド(Go API)とフロントエンド(Next.js)で、ワークフローを2つに分けた。

```text
mainにpush
  ├─ Goのコードの変更 → backend.yml
  │    ① 検査: gofmt → go vet → staticcheck → go test(MySQLを使う結合テスト込み)
  │    ② デプロイ(①が合格したときだけ): ビルド → ECRにpush → ECSにBlue/Greenでデプロイ → 疎通確認
  └─ frontend/の変更 → frontend.yml
       ① 検査: 型チェック(tsc) → ESLint
       ② デプロイ(①が合格したときだけ): ビルド → ECRにpush → ECSにBlue/Greenでデプロイ → 疎通確認
```

### カバーしている範囲

| 課題の要件 | バックエンド | フロントエンド |
|---|---|---|
| 静的解析(Step3・Step6で組み込んだもの) | `gofmt`・`go vet`・`staticcheck` | `tsc --noEmit`・ESLint |
| 自動テスト | `go test`。結合テストは、ワークフローの中で起動したMySQLに対して実行する | 未導入(Step6で任意としたため。型チェックとESLintで品質を確かめる) |
| コンテナイメージのビルドとレジストリへのpush | Go APIのイメージをECRへ | Next.jsのイメージをECRへ |
| コンテナ実行環境(Step10)へのデプロイ | ECSのサービス`smatsumae-devops-camp-api` | ECSのサービス`smatsumae-devops-camp-web` |
| (任意)無停止の切り替え | ECS標準のBlue/Green | ECS標準のBlue/Green |
| 公開URLの疎通確認 | `/health`と、認証が必要なAPIの応答 | 画面のHTML |


## 2. 実装コード

- GitHubリポジトリ: <https://github.com/soshimatsumae/devops-camp>
- [.github/workflows/backend.yml](../../.github/workflows/backend.yml)(Go API)
- [.github/workflows/frontend.yml](../../.github/workflows/frontend.yml)(Next.js)
- [infra/cloudformation/cicd.yaml](../../infra/cloudformation/cicd.yaml)(OIDCとIAMロール)
- [infra/cloudformation/app.yaml](../../infra/cloudformation/app.yaml)(Blue/Green用の変更を含む)

## 3. 動作確認

<!-- CI/CDが自動で実行される様子をGitHub Actionsの実行結果のスクリーンショットで記載する。加えて、アプリケーションの仕様に応じた疎通確認結果を記載する -->

### 3-1. pushをきっかけに自動で動く

画面のタイトルに「(CI/CD確認)」を足すコミット(`5639785`)と、`main`関数のコメントを足すコミット(`b137884`)を、別々にpushした。それぞれのpushで、対応するワークフローだけが動いた。

Actionsの実行の一覧。上の2つが、この2つのpushで動いた成功の実行。下の2つは、3-4で説明する、最初に失敗した実行。

![ワークフローの実行の一覧](./images/step11-actions-failed.png)

バックエンドの実行。検査(check)が通り、デプロイ(deploy)に進んで成功している。

![バックエンドの実行](./images/step11-actions-backend.png)

フロントエンドの実行。こちらも検査からデプロイまで成功している。

![フロントエンドの実行](./images/step11-actions-frontend.png)

検査のジョブでは、テストが`PASS 32件・SKIP 0件・FAIL 0件`だった。SKIPが0件なので、手元では飛ばしていた結合テストも、CIで実際に実行されている。

### 3-2. 公開URLに反映された

デプロイのあと、動いているタスク定義のイメージのタグが、pushしたコミットのIDと一致していることを確かめた。

| サービス | 動いているイメージのタグ | pushしたコミット |
|---|---|---|
| `smatsumae-devops-camp-api` | `b137884` | `main`関数のコメントを足したコミット |
| `smatsumae-devops-camp-web` | `5639785` | 画面のタイトルを変えたコミット |

2つのサービスとも、デプロイの状態(`rolloutState`)は`COMPLETED`。

画面のタイトルも、`curl`で取ったHTMLの`<title>`と、ブラウザのタブの両方で、「見積もり振り返りタスク管理 (CI/CD確認)」に変わっていることを確かめた。最初にブラウザで開いたときは、変更前のタイトルのままに見えたが、ブラウザが古い表示を覚えていただけで、強制再読み込みで新しくなった(サーバーのHTMLは、はじめから新しい版だった)。

### 3-3. 疎通確認

デプロイの直後に、ワークフローの中で、公開URL(ALB)に対して次の確認を自動で行い、すべて期待どおりだった。

| 対象 | リクエスト | 期待 | 結果 | 何を確かめているか |
|---|---|---|---|---|
| バックエンド | `GET /health` | 200 | 200 | APIが起動し、ヘルスチェックに応答する |
| バックエンド | `GET /tasks`(トークンなし) | 401 | 401 | ALBの振り分けでAPIまで届き、認証が効いている |
| バックエンド | `GET /lists`(トークンなし) | 401 | 401 | 同上 |
| フロントエンド | `GET /` | 200 | 200 | 画面が返る |
| フロントエンド | `GET /`のHTML | `<title>`がある | あり | 画面のHTMLが正しく返っている |

### 3-4. 失敗した実行(OIDCの条件の食い違い)

`Not authorized to perform sts:AssumeRoleWithWebIdentity`で失敗した。原因は、このリポジトリのOIDCの`sub`(GitHubが送る証明の中身)が、リポジトリ名ではなく数字のIDを含む形(`repo:<オーナー>@<ID>/<リポジトリ>@<ID>:ref:refs/heads/main`)になっていて、ロールの条件と合わなかったこと。`gh api repos/<オーナー>/<リポジトリ>/actions/oidc/customization/sub`で実際の形を確かめ、`cicd.yaml`の条件を直したところ、通った。

失敗した2つの実行(`37ad20e`)は、3-1の一覧の下の2つ。同じ原因で、2回とも失敗した。

## 4. 机上確認

<!-- 任意課題(デプロイ方式・ブランチ保護)に取り組んだ場合は、設定がわかる画面のスクリーンショットを添付し、その方針を記載する -->

### 4-1. デプロイ方式: Blue/Green

**設定画面**

ECSの「サービスデプロイ」のタイムライン。CI/CDがデプロイしたとき、Blue/Greenの流れが、実際にこの順で進んだことが分かる。緑色(新しい版)のタスクを2つ起動し、本番のトラフィックを移し、ベイク時間の5分を待ってから、ブルー(旧版)のタスクを終了している。

![ECSサービスのデプロイのタイムライン](./images/step11-ecs-bluegreen.png)

サービスの設定は、`aws ecs describe-services`で次のとおり確認した。

```json
{
    "maximumPercent": 200,
    "minimumHealthyPercent": 100,
    "strategy": "BLUE_GREEN",
    "bakeTimeInMinutes": 5
}
```

設定の内容は次のとおり。

| 項目 | 設定 |
|---|---|
| デプロイの戦略 | `BLUE_GREEN` |
| ベイク時間 | 5分 |
| ターゲットグループ | api・webとも、本番用と切り替え用の2つ(`-tg`と`-tg-alt`) |
| ALBの振り分け | リスナールールで、2つのターゲットグループを重み付きで並べる(切り替え前は本番用が100、切り替え用が0)。ECSがデプロイのたびに、この重みを書き換える |
| ECS用のロール | ECSがALBの振り分けを書き換えるためのIAMロール(`AmazonECSInfrastructureRolePolicyForLoadBalancers`) |


### 4-2. ブランチ保護

取り組んでいない。`main`への直接pushを続ける形のまま、CI/CDを動かした。そのため、検査に失敗したコミットも`main`には入る(デプロイされないだけ)。

## 5. まとめ

<!-- 実装中に苦労したこと、工夫したこと、学んだこと -->


### 工夫したこと

- **アクセスキーを使わない**: GitHub ActionsからAWSへのログインは、OIDCにした。アクセスキーをGitHubに保存しないので、漏れる心配がない。ロールの権限は、このアプリのECRとECSの操作だけに絞り、貸す相手も「このリポジトリの`main`ブランチ」だけにした
- **変更した側だけを動かす**: `paths`で、Goの変更はバックエンド、`frontend/`の変更はフロントエンドのワークフローだけが動くようにした。Next.jsのビルドは数分かかるので、Goだけ直したときに待たなくてよい
- **結合テストを毎回実行する**: 手元では`TEST_MYSQL_DSN`がないと飛ばしていた結合テストを、サービスコンテナの使い捨てのMySQLで、CIでは毎回実行する形にした。テストは`PASS 32件・SKIP 0件`だった
- **検査に落ちたらデプロイしない**: デプロイのジョブに`needs: check`を付けた
- **デプロイの直後に、公開URLを自動で確認する**: `/health`・認証が必要なAPI・画面のHTMLを確かめ、反映されたことをワークフローの中で確認できるようにした
- **イメージのタグをコミットのIDにした**: 動いているイメージから、どのコードかをすぐ特定できる。今回も、タスク定義のタグが、pushしたコミットのIDと一致することで、反映を確かめられた

### 所感

- 定常業務で使っている（あるいは、なんとなく動いているCICD）の仕組みを感覚的でなく、理屈として理解できた
- デプロイの方法についてはこれまでの業務では意識してこなかったが、さまざまな方法について理解し、未知の手法を実践することができた

### 残っている課題・リスク

| 課題・リスク | 起きること | 対策の案 |
|---|---|---|
| CloudFormationの`ImageTag`と、実際に動いているイメージがずれる | CIがデプロイしたあとに、appスタックを`ImageTag`の古い値で`deploy`し直すと、古いイメージに戻ってしまう | appスタックを更新するときは、`ImageTag`に今動いているタグを渡す。または、イメージのタグをParameter Storeから読む |
| ALBの重みも、ECSが書き換える | appスタックのテンプレートの重み(100と0)と、実際の重みが違うことがある | appスタックを気軽にデプロイし直さない |
| ブランチ保護をしていない | 検査に失敗したコミットも、`main`には入る(デプロイはされない) | PRとCIの合格を必須にする(任意課題) |
| フロントエンドの自動テストがない | 型チェックとESLintで防げない不具合は、デプロイされる | Vitestなどで、`lib/`の関数のテストを足す |
| 旧版に戻す操作を試していない | ベイク時間のあいだに戻せるはずだが、実際の手順と所要時間は確かめていない | 失敗するイメージをわざとデプロイして、戻す操作を試す |
| 自動テストと自動ロールバックはやっていない | Lambdaのライフサイクルフックを設定していないため、切り替え後に「テストして、だめなら自動で戻す」ことはできない。サーキットブレーカーもBlue/Greenと併用できないので外した。デプロイ後の疎通確認は、失敗を知らせるだけで、戻さない | ライフサイクルフックにLambdaを置き、切り替え後にテストして、失敗したら自動で戻す |
| ワークフローの待ち時間の差を調べていない | ECSのデプロイは7分9秒だが、ワークフローの「ECSにデプロイ」は10〜15分かかった | Actionsが、サービスの安定を待つ方法を確かめる |

## 付録: 構築手順と設定値

削除したあとに作り直せるよう、手順を残す。コマンドは、手元のMac(AWS CLIの認証設定済み)のターミナルで実行する。

### スタックの構成

Step10の4つに、`cicd`を足した5つ。依存する順に作り、消すときは逆の順にする。

| 順 | スタック名 | テンプレート | 中身 |
|---|---|---|---|
| 1 | `smatsumae-devops-camp-network` | `network.yaml` | VPC、サブネット、NATゲートウェイ、セキュリティグループ |
| 2 | `smatsumae-devops-camp-ecr` | `ecr.yaml` | ECRのリポジトリ2つ |
| 3 | `smatsumae-devops-camp-database` | `database.yaml` | RDS for MySQL(Multi-AZ) |
| 4 | `smatsumae-devops-camp-app` | `app.yaml` | ALB・ターゲットグループ(各2つ)・ECS・スケーリング(**Blue/Green版**) |
| 5 | `smatsumae-devops-camp-cicd` | `cicd.yaml` | GitHubのOIDCプロバイダーと、デプロイ用のIAMロール |

### 1. AWS側を作る

1〜4は、[Step10の付録](./step10.md#付録-構築手順と設定値)の手順0〜7と同じ。appスタックは、Blue/Green版のテンプレートになっている。作る前に、`/smatsumae-devops-camp/db-password`と`jwt-secret`が、Parameter Storeにあることを確かめる。DBを作り直したら、手順5で`db-host`と`mysql-dsn`を上書きする。

### 2. cicdスタックを作る

OIDCプロバイダー(アカウントに1つしか作れない)とIAMロールを作る。作る前に、アカウントにGitHubのOIDCプロバイダーがないことを確かめる。

```bash
aws iam list-open-id-connect-providers --query "OpenIDConnectProviderList[].Arn" --output text
```

何も表示されなければ、作れる。リポジトリの`sub`の形(数字のIDを含む)は、次で確かめ、`cicd.yaml`の`GitHubSubjectPrefix`と合っているかを見る。

```bash
gh api repos/soshimatsumae/devops-camp/actions/oidc/customization/sub
```

```bash
aws cloudformation deploy --stack-name smatsumae-devops-camp-cicd --template-file infra/cloudformation/cicd.yaml --capabilities CAPABILITY_NAMED_IAM
```

### 3. GitHubにSecretと変数を登録する

ロールのARNと、公開URL(ALBのアドレス)は、リポジトリがpublicなので、ファイルに書かず、GitHubの設定に置く。

```bash
ROLE_ARN=$(aws cloudformation describe-stacks --stack-name smatsumae-devops-camp-cicd --query "Stacks[0].Outputs[?OutputKey=='GitHubActionsRoleArn'].OutputValue" --output text)
```

```bash
gh secret set AWS_ROLE_ARN --repo soshimatsumae/devops-camp --body "$ROLE_ARN"
```

```bash
ALB=$(aws cloudformation describe-stacks --stack-name smatsumae-devops-camp-app --query "Stacks[0].Outputs[?OutputKey=='AlbDnsName'].OutputValue" --output text)
```

```bash
gh variable set APP_URL --repo soshimatsumae/devops-camp --body "http://$ALB"
```

| 名前 | 種類 | 値 | 使う場所 |
|---|---|---|---|
| `AWS_ROLE_ARN` | Secret | GitHub Actionsが借りるIAMロールのARN | 2つのワークフローの「AWSにログイン」 |
| `APP_URL` | 変数 | `http://<ALBのアドレス>` | 2つのワークフローの「疎通確認」 |

### 4. 動かす

AWS側を作り、Secretと変数を登録したあとで、`main`に、バックエンドかフロントエンドのファイルの変更をpushする。AWS側がない状態でpushすると、デプロイのジョブが失敗する。

### 5. 削除(課金を止める)

作った順の逆に、1つ消してから、次を消す。`database`と`ecr`は、互いに依存しないので並行できる。`network`は、`database`が消えてから。CloudShellのVPC環境が残っていると、`network`の削除に失敗する。

```bash
aws cloudformation delete-stack --stack-name smatsumae-devops-camp-cicd
```

```bash
aws cloudformation wait stack-delete-complete --stack-name smatsumae-devops-camp-cicd
```

`app`・`database`・`ecr`・`network`も、スタック名を変えて、同じ形で行う。最後に、残っていないことを確かめる。

```bash
aws cloudformation list-stacks --query "StackSummaries[?starts_with(StackName,'smatsumae') && StackStatus!='DELETE_COMPLETE'].[StackName,StackStatus]" --output table
```

GitHubのSecretと変数も消す。

```bash
gh secret delete AWS_ROLE_ARN --repo soshimatsumae/devops-camp
```

```bash
gh variable delete APP_URL --repo soshimatsumae/devops-camp
```
