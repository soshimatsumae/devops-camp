# Step10 課題提出: コンテナ2

Step10の課題ページ([final-challenge/app/step10](https://devopscamp.reheartcloud.com/final-challenge/app/step10/assignment))に沿って、Step9でコンテナ化したGo APIとNext.jsをECRにpushし、ECS(Fargate)で動かす。Step8のEC2ベースの構成を、コンテナベースの構成に置き換える。

## 1. 概要

<!-- 今回追加した構成の特徴・採用したサービスを簡潔に書く -->

TODO

## 2. インフラ構成図

<!-- Step9の構成を発展させたインフラ構成図を画像で添付する -->

TODO

## 3. 動作確認

<!-- デプロイ後のURLに対する3種類の疎通確認(curl)の実行結果 -->

TODO

## 4. 机上確認

<!-- 可用性・スケーリングの設定がわかる画面のスクリーンショットと、なぜ合格基準を満たしているか -->

TODO

## 5. まとめ

<!-- 苦労したこと、工夫したこと、学んだこと -->

TODO

## 付録: 構築手順と設定値

削除したあとに作り直せるよう、手順を残す。リソースはCloudFormationのテンプレート([infra/cloudformation/](../../infra/cloudformation/))で作り、コマンドはすべてAWSコンソールのCloudShellで実行する。

### 方針

| 項目 | Step8 | Step10 |
|---|---|---|
| リージョン | 東京(ap-northeast-1) | 大阪(ap-northeast-3)。共有アカウントの東京リージョンは、ほかの参加者のVPCでVPCの上限(1リージョンあたり5つ)に達していて作れなかった。AZは3a・3cを使う |
| 作り方 | コンソールで1つずつ手作業 | CloudFormation。4つのスタックに分け、CloudShellから`aws cloudformation deploy`で作る |
| アプリを動かす場所 | EC2(Auto Scalingグループ) | ECS on Fargate(サービス) |
| アプリの準備 | EC2の起動時にユーザーデータでビルド | CloudShellで一度だけビルドしてECRにpushし、起動時はイメージを取得するだけ |
| Next.jsを置くサブネット | パブリック | APP用プライベート(Go APIと同じ)。外へはNAT経由で出る |
| ターゲットグループのターゲットの種類 | インスタンス | IPアドレス(Fargateはタスクごとに自分のIPアドレスを持つため) |
| 秘密情報の渡し方 | ユーザーデータがParameter Storeを読み、接続文字列を組み立てる | タスク定義の「シークレット」で、Parameter Storeの値を環境変数として渡す。接続文字列は丸ごと1つのパラメータに入れる |
| テーブルの作成 | ユーザーデータで`schema.sql`を実行 | VPCの中で起動したCloudShellから、`schema.sql`を一度だけ実行 |
| スケーリング | ターゲット追跡(CPU 70%)、最小2・最大4 | Go APIはステップスケーリング(CPU 70%超で+1、30%未満で-1)、最小2・最大6。Next.jsは2つで固定 |

### スタックの構成

依存する順に作る。前のスタックの値(VPCのIDなど)は、エクスポートで次のスタックに渡す。

| 順 | スタック名 | テンプレート | 中身 |
|---|---|---|---|
| 1 | `smatsumae-devops-camp-network` | `network.yaml` | VPC、サブネット6つ、インターネットゲートウェイ、NATゲートウェイ(3aのみ)、ルートテーブル、セキュリティグループ5つ |
| 2 | `smatsumae-devops-camp-ecr` | `ecr.yaml` | ECRのリポジトリ2つ(`smatsumae-devops-camp-api`・`smatsumae-devops-camp-web`) |
| 3 | `smatsumae-devops-camp-database` | `database.yaml` | RDS for MySQL 8.4(Multi-AZ、db.t3.micro)、DBサブネットグループ |
| 4 | `smatsumae-devops-camp-app` | `app.yaml` | タスク実行ロール、ALB・ターゲットグループ、ECSのクラスター・タスク定義・サービス、Go APIのスケーリング設定とCloudWatchアラーム |

手作業は、スタックの間の3か所(イメージのpush、Parameter Storeへの登録、テーブルの作成)だけ。

### 0. 事前準備

- テンプレートと`frontend/Dockerfile`を含むコミットをGitHubにpushしておく(CloudShellはGitHubからコードを取得する)
- AWSコンソールの右上のリージョンを「アジアパシフィック(大阪)」にしてから、画面右上のアイコンでCloudShellを開く
- CloudShellで、コードを取得してリージョンを指定する

  ```bash
  git clone https://github.com/soshimatsumae/devops-camp.git
  cd devops-camp
  export AWS_REGION=ap-northeast-3
  ```

CloudShellを開き直したときは、`cd devops-camp`と`export AWS_REGION=ap-northeast-3`をもう一度実行する。

### 1. 秘密情報をParameter Storeに登録する

DBのパスワードと`JWT_SECRET`を、ランダムな値で作ってそのまま登録する。値は画面に表示されず、自分で控える必要もない(必要なときはParameter Storeから読む)。

```bash
aws ssm put-parameter --name /smatsumae-devops-camp/db-password --type SecureString --value "$(openssl rand -hex 16)"
aws ssm put-parameter --name /smatsumae-devops-camp/jwt-secret --type SecureString --value "$(openssl rand -hex 32)"
```

すでに登録済みで作り直すときは、末尾に`--overwrite`を付ける。

### 2. ネットワークとECRのスタックを作る

```bash
aws cloudformation deploy --stack-name smatsumae-devops-camp-network --template-file infra/cloudformation/network.yaml
aws cloudformation deploy --stack-name smatsumae-devops-camp-ecr --template-file infra/cloudformation/ecr.yaml
```

### 3. DBのスタックを作る(10〜20分かかる)

```bash
aws cloudformation deploy --stack-name smatsumae-devops-camp-database --template-file infra/cloudformation/database.yaml
```

コマンドは作成が終わるまで戻ってこない。待つ間にCloudShellのタブをもう1つ開き(「+」→「New tab」)、4を進める。

### 4. イメージをビルドしてECRにpushする

イメージのタグは、今のコミットのID(短い形)にする。どのコードから作ったイメージかが分かるようにするため。

```bash
TAG=$(git rev-parse --short HEAD)
REGISTRY=$(aws sts get-caller-identity --query Account --output text).dkr.ecr.ap-northeast-3.amazonaws.com
echo "$TAG"
aws ecr get-login-password | docker login --username AWS --password-stdin "$REGISTRY"

docker build -t "$REGISTRY/smatsumae-devops-camp-api:$TAG" .
docker push "$REGISTRY/smatsumae-devops-camp-api:$TAG"

# CloudShellはディスクが小さいため、Next.jsをビルドする前に不要なイメージを消して空きを作る
docker system prune -af

# APIの接続先を空にしてビルドする。画面は /tasks のような相対パスで、開いているALBへリクエストを送る
docker build --build-arg NEXT_PUBLIC_API_BASE_URL= -t "$REGISTRY/smatsumae-devops-camp-web:$TAG" frontend
docker push "$REGISTRY/smatsumae-devops-camp-web:$TAG"
```

`echo "$TAG"`で表示されたタグを控えておく(7で使う)。

### 5. 接続文字列をParameter Storeに登録する

3のDBのスタックができてから実行する。RDSのエンドポイントとパスワードを読み、Go APIが使う接続文字列(`MYSQL_DSN`)を組み立てて登録する。

```bash
DB_HOST=$(aws cloudformation describe-stacks --stack-name smatsumae-devops-camp-database --query "Stacks[0].Outputs[?OutputKey=='DbEndpoint'].OutputValue" --output text)
DB_PASSWORD=$(aws ssm get-parameter --name /smatsumae-devops-camp/db-password --with-decryption --query Parameter.Value --output text)
aws ssm put-parameter --overwrite --name /smatsumae-devops-camp/db-host --type String --value "$DB_HOST"
aws ssm put-parameter --overwrite --name /smatsumae-devops-camp/mysql-dsn --type SecureString --value "admin:${DB_PASSWORD}@tcp(${DB_HOST}:3306)/devops_camp?parseTime=true&charset=utf8mb4"
```

| 名前 | 種類 | 値 | 使う場所 |
|---|---|---|---|
| `/smatsumae-devops-camp/db-password` | SecureString | RDSのマスターパスワード | RDSの作成(database.yaml)、テーブルの作成 |
| `/smatsumae-devops-camp/jwt-secret` | SecureString | JWTの署名に使う秘密の文字列 | Go APIのタスク |
| `/smatsumae-devops-camp/db-host` | String | RDSのエンドポイント | テーブルの作成 |
| `/smatsumae-devops-camp/mysql-dsn` | SecureString | `admin:<パスワード>@tcp(<エンドポイント>:3306)/devops_camp?parseTime=true&charset=utf8mb4` | Go APIのタスク |

### 6. テーブルを作る(VPCの中のCloudShell)

RDSはDB用のプライベートサブネットにあり、通常のCloudShellからはつながらない。VPCの中にCloudShellを起動して、`schema.sql`を実行する。データベース`devops_camp`はRDSの作成時にできている。

1. CloudShellの「アクション」(または「+」)→「Create VPC environment」で、次の設定で作る

   | 項目 | 値 |
   |---|---|
   | 名前 | `smatsumae-schema` |
   | VPC | `devops-camp` |
   | サブネット | `devops-camp-app-3a`(NAT経由で外へ出られるため、mysqlコマンドを入れられる) |
   | セキュリティグループ | `db-client-sg`(`db-sg`がこのグループからの3306を許可している) |

2. VPC環境のCloudShellで実行する

   ```bash
   export AWS_REGION=ap-northeast-3
   sudo dnf install -y https://dev.mysql.com/get/mysql84-community-release-el9-1.noarch.rpm
   sudo dnf install -y mysql-community-client
   curl -fsSL -o schema.sql https://raw.githubusercontent.com/soshimatsumae/devops-camp/main/schema.sql

   DB_HOST=$(aws ssm get-parameter --name /smatsumae-devops-camp/db-host --query Parameter.Value --output text)
   # MYSQL_PWD に入れると、mysqlコマンドの引数にパスワードを書かずに済む
   export MYSQL_PWD=$(aws ssm get-parameter --name /smatsumae-devops-camp/db-password --with-decryption --query Parameter.Value --output text)
   mysql -h "$DB_HOST" -u admin devops_camp < schema.sql
   mysql -h "$DB_HOST" -u admin devops_camp -e "SHOW TABLES;"
   ```

   `SHOW TABLES;`で`lists`・`tasks`・`users`などが表示されれば成功。

3. VPC環境のCloudShellを削除する(残っているとVPCの中にネットワークの口が残り、あとでネットワークのスタックを削除できなくなる)

### 7. アプリのスタックを作る

`<タグ>`は4で控えたタグに置き換える。IAMロールを名前付きで作るため、`--capabilities CAPABILITY_NAMED_IAM`が必要。

```bash
aws cloudformation deploy --stack-name smatsumae-devops-camp-app --template-file infra/cloudformation/app.yaml --capabilities CAPABILITY_NAMED_IAM --parameter-overrides ImageTag=<タグ>
```

ECSのサービスが、タスクが正常に動くまで待つため、5〜10分かかる。タスクが起動に失敗し続けると、デプロイが止まって作成が失敗する。そのときは、CloudWatch Logsの`/ecs/smatsumae-devops-camp-api`(または`-web`)でコンテナのログを確認する。

### 8. 動作確認

```bash
ALB=$(aws cloudformation describe-stacks --stack-name smatsumae-devops-camp-app --query "Stacks[0].Outputs[?OutputKey=='AlbDnsName'].OutputValue" --output text)
echo "http://$ALB/"
curl -i "http://$ALB/health"
```

`HTTP/1.1 200 OK`と`{"status":"ok"}`が返れば成功。ブラウザで`http://<ALBのDNS名>/`を開き、新規登録・ログイン・タスクの作成を確認する。

### 9. 削除(課金を止める)

**大阪リージョンで**実行する。作ったのと逆の順番で消す。

```bash
aws cloudformation delete-stack --stack-name smatsumae-devops-camp-app
aws cloudformation wait stack-delete-complete --stack-name smatsumae-devops-camp-app
aws cloudformation delete-stack --stack-name smatsumae-devops-camp-database
aws cloudformation wait stack-delete-complete --stack-name smatsumae-devops-camp-database
aws cloudformation delete-stack --stack-name smatsumae-devops-camp-ecr
aws cloudformation wait stack-delete-complete --stack-name smatsumae-devops-camp-ecr
aws cloudformation delete-stack --stack-name smatsumae-devops-camp-network
aws cloudformation wait stack-delete-complete --stack-name smatsumae-devops-camp-network
```

- ECRのリポジトリは中のイメージごと、RDSは最終スナップショットを作らずに消える(テンプレートでそう設定している)
- 6で作ったVPC環境のCloudShellが残っていると、ネットワークのスタックの削除が失敗する。先に消しておく
- Parameter Store(標準のパラメータ)は無料なので、作り直しに備えて残してよい
- 削除後、CloudFormationの画面(大阪)でスタックが残っていないこと、請求ダッシュボードで料金が増えていないことを確認する
