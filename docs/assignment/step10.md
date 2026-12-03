# Step10 課題提出: コンテナ2

Step10の課題ページ([final-challenge/app/step10](https://devopscamp.reheartcloud.com/final-challenge/app/step10/assignment))に沿って、Step9でコンテナ化したGo APIとNext.jsをECRにpushし、ECS(Fargate)で動かす。Step8のEC2ベースの構成を、コンテナベースの構成に置き換える。

## 1. 概要

### 構成の特徴

- Go APIとNext.jsのイメージを手元のMacでビルドしてECRにpushし、ECS on Fargateで動かす。Step8ではEC2の起動のたびにビルドしていたが、起動時はイメージを取得して動かすだけになった
- Go API・Next.jsのタスクは、どちらもAPP用プライベートサブネットに置き、2つのAZ(ap-northeast-3a・3c)に分ける。インターネットからはALB経由でしか届かない
- ALBはパスで振り分ける。`/health`・`/auth/*`・`/tasks*`・`/lists*`はGo APIへ、それ以外(画面)はNext.jsへ送る。Next.jsはAPIの接続先を空にしてビルドし、ブラウザは同じALBへ相対パスでリクエストを送る
- DBはStep8と同じく、DB用プライベートサブネットのRDS for MySQL 8.4(Multi-AZ)。Go APIだけが接続できる
- DBの接続文字列と`JWT_SECRET`はParameter Storeに暗号化して置き、タスク定義の「シークレット」で環境変数として渡す。テンプレートにもイメージにも値は残らない
- Go APIは、CPU使用率に応じてタスク数を2〜6の間で増減する(70%超で+1、30%未満で-1)。Next.jsは2つで固定
- リソースはすべてCloudFormationで作る。network・ecr・database・appの4つのスタックに分け、コマンドで作り直し・削除ができる
- 共有アカウントの東京リージョンはVPCの上限に達していたため、大阪リージョン(ap-northeast-3)に作った

Step8からの違いは、[付録の「方針」](#方針)の表にまとめた。

## 2. インフラ構成図

<!-- Step9の構成を発展させたインフラ構成図を画像で添付する -->

![インフラ構成図](../infra/architecture-step10.png)

編集用の元ファイルは [architecture-step10.drawio](../infra/architecture-step10.drawio)。

## 3. 動作確認

<!-- デプロイ後のURLに対する3種類の疎通確認(curl)の実行結果 -->

公開URLは、ALBのDNS名(`http://smatsumae-devops-camp-alb-545895023.ap-northeast-3.elb.amazonaws.com/`)。ALBがパスで振り分け、`/health`・`/auth/*`・`/tasks*`はGo APIのタスクへ送る。確認後に環境は削除したため、このURLは現在つながらない。

```bash
ALB=$(aws cloudformation describe-stacks --stack-name smatsumae-devops-camp-app --query "Stacks[0].Outputs[?OutputKey=='AlbDnsName'].OutputValue" --output text)
```

### 3-1. 疎通確認(ヘルスチェック)

```text
$ curl -i "http://$ALB/health"
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"ok"}
```

### 3-2. 書き込み確認(ユーザー登録・タスク作成)

ユーザー登録とタスク作成がどちらも`201 Created`になり、RDSにデータが書き込まれた。

```text
$ curl -i -X POST "http://$ALB/auth/register" -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123","name":"テスト"}'
HTTP/1.1 201 Created
Content-Type: application/json

{"id":1,"email":"test@example.com","name":"テスト","created_at":"2026-12-03T02:45:11Z"}
```

ログインして受け取ったトークンを`TOKEN`に入れ、タスクを作成した。

```text
$ TOKEN=$(curl -s -X POST "http://$ALB/auth/login" -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}' | sed -E 's/.*"access_token":"([^"]+)".*/\1/')
$ curl -i -X POST "http://$ALB/tasks" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"ECS動作確認","estimated_hours":1.5}'
HTTP/1.1 201 Created
Content-Type: application/json

{"id":1,"parent_id":null,"list_id":null,"title":"ECS動作確認","description":null,"status":"todo","estimated_hours":1.5,"actual_hours":null,"due_date":null,"completed_at":null,"created_at":"2026-12-03T02:45:28Z","updated_at":"2026-12-03T02:45:28Z"}
```

### 3-3. 読み取り確認(タスク一覧)

書き込んだタスクを、RDSから読み取って返した。

```text
$ curl -i "http://$ALB/tasks" -H "Authorization: Bearer $TOKEN"
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":1,"parent_id":null,"list_id":null,"title":"ECS動作確認","description":null,"status":"todo","estimated_hours":1.5,"actual_hours":null,"due_date":null,"completed_at":null,"created_at":"2026-12-03T02:45:28Z","updated_at":"2026-12-03T02:45:28Z"}],"meta":{"page":1,"per_page":20,"total_count":1,"total_pages":1}}
```

### 3-4. フロントエンド(ブラウザ)

ブラウザでALBのURLを開き、3-2で登録したユーザーでログインすると、curlで作ったタスク「ECS動作確認」(想定1.5h)が一覧に表示された。画面はNext.jsのタスク、データはGo APIのタスクとRDSから返っている。

![ブラウザでの表示](./images/step10-web.png)

## 4. 机上確認

<!-- 可用性・スケーリングの設定がわかる画面のスクリーンショットと、なぜ合格基準を満たしているか -->

### 4-1. 可用性: 1つのコンテナに障害が起きても処理が続く

**設定画面**

ECSのクラスター。Go API(`smatsumae-devops-camp-api`)とNext.js(`smatsumae-devops-camp-web`)のタスクが、それぞれ2つずつ実行中になっている。

![ECSのタスク一覧](./images/step10-ecs-tasks.png)

Go APIのターゲットグループ。2つのタスクが、別々のAZ(ap-northeast-3aとap-northeast-3c)でHealthyになっている。

![ターゲットグループのターゲット](./images/step10-tg-targets.png)

ALBのヘルスチェックの設定。30秒ごとに`/health`を呼び、3回続けて失敗したタスクを異常と判定する。

![ターゲットグループのヘルスチェック](./images/step10-tg-healthcheck.png)

**合格基準を満たしている理由**

1つのタスクに障害が起きたときは、次の流れで処理が続く。

1. ALBのヘルスチェックで、応答しないタスクが3回続けて失敗すると、異常と判定する(最大で約1分半)
2. ALBは、異常なタスクへのリクエストの振り分けをやめ、もう1つの正常なタスクにだけ送る。そのため、利用者からはAPIが応答し続ける
3. ECSのサービスは、タスクの数を常に2つ以上に保とうとする。異常になったタスクを止め、代わりの新しいタスクを自動で起動する
4. 新しいタスクがヘルスチェックに2回続けて成功すると、ALBの振り分け先に戻る

タスクは2つのAZに分けて置いているため、1つのAZ全体に障害が起きても、もう1つのAZのタスクで応答を続けられる。DBもRDSのMulti-AZ構成で、別のAZにスタンバイを持つ。

**実際に試した結果**

Go APIのタスクを1つ手動で止め(障害の代わり)、直後から3秒ごとに`/health`を20回(約1分)呼んだ。すべて`200`が返り、APIは応答し続けた。ECSのタスクを止めると、ECSはそのタスクを先にALBの振り分け先から外してから止めるため、止めている途中のタスクにリクエストが送られることもない。

```text
$ TASK=$(aws ecs list-tasks --cluster smatsumae-devops-camp-cluster --service-name smatsumae-devops-camp-api --query "taskArns[0]" --output text)
$ aws ecs stop-task --cluster smatsumae-devops-camp-cluster --task "$TASK" --reason "availability test" --query "task.desiredStatus" --output text
STOPPED
$ for i in $(seq 1 20); do echo "$(date +%T) $(curl -s -o /dev/null -w '%{http_code}' http://$ALB/health)"; sleep 3; done
12:43:58 200
12:44:01 200
12:44:04 200
(中略。すべて200)
12:44:53 200
12:44:56 200
```

止めたタスクは、ECSが自動で補充した。次の画像は、1回目に止めたとき(12:40)のGo APIのサービスのイベント(下から古い順)。止めるタスクをALBの振り分け先から外し、処理中の通信が終わるのを待ってから止め、代わりのタスクを1つ起動してALBに登録し、約1分で元の2つの状態(steady state)に戻っている。

![ECSのサービスのイベント](./images/step10-ecs-events.png)

### 4-2. スケーリング: 需要に応じてコンテナの数を増減する

**設定画面**

Go APIのサービスのAuto Scaling。タスク数は最小2・最大6で、ステップスケーリングのポリシーを2つ(増やす`scale-out`、減らす`scale-in`)設定している。

![サービスのAuto Scaling](./images/step10-autoscaling.png)

増やす側のCloudWatchアラーム。サービス全体の平均CPU使用率を1分ごとに見て、70%を超える状態が2回続くとアラーム状態になり、`scale-out`のポリシーでタスクを1つ増やす。確認したときは負荷がないため「OK」になっている。

![CPU使用率が高いときのアラーム](./images/step10-alarm-high.png)

減らす側のCloudWatchアラーム。30%を下回る状態が5回続くとアラーム状態になり、`scale-in`のポリシーでタスクを1つ減らす。確認したときは負荷がないため「アラーム状態」になっているが、すでに最小の2つのため、タスクはそれ以上減らない。

![CPU使用率が低いときのアラーム](./images/step10-alarm-low.png)

**合格基準を満たしている理由**

| 要件 | 設定 |
|---|---|
| 最小コンテナ数: 2 | Auto Scalingの最小タスク数を2にした |
| 最大コンテナ数: 6 | Auto Scalingの最大タスク数を6にした |
| スケールアウトの契機: CPU使用率が70%を超えたとき | `cpu-high`アラーム(CPUUtilization > 70)が`scale-out`ポリシー(+1)を動かす |
| スケールインの契機: CPU使用率が30%を下回ったとき | `cpu-low`アラーム(CPUUtilization < 30)が`scale-in`ポリシー(-1)を動かす |

想定する増減の流れ:

- 需要が増えたとき: アクセスが増えてGo APIの平均CPU使用率が70%を超える状態が2分続くと、タスクが1つ増える。増えたあと60秒(クールダウン)待ってもまだ70%を超えていれば、さらに1つ増やす。最大6つまで増える
- 需要が減ったとき: 平均CPU使用率が30%を下回る状態が5分続くと、タスクが1つ減る。120秒待ってもまだ下回っていれば、さらに1つ減らす。最小の2つより少なくはならない

減らす側は、増やす側より判定を長く(5分)、待ち時間も長く(120秒)した。一時的にアクセスが途切れただけで減らし、すぐまた増やす、という繰り返しを防ぐため。

ターゲット追跡(目標のCPU使用率を1つ決める方式)ではなく、ステップスケーリングにしたのは、要件の「70%を超えたら増やす」「30%を下回ったら減らす」という2つのしきい値を、そのまま設定として表せるため。

## 5. まとめ

<!-- 苦労したこと、工夫したこと、学んだこと -->

### 苦労したこと

- **リージョンを変えることになった**：共有アカウントの東京リージョンは、ほかの参加者のVPCで上限(5つ)に達していて、VPCを作れなかった。大阪リージョンに切り替え、Step8で東京に作ったParameter Storeの値も大阪で作り直した
- **どこでコマンドを実行するかの整理**：手順はCloudShellで実行する想定だったが、実際には手元のMacのターミナルで実行していた。Apple SiliconのMacでビルドしたイメージはARM64向けになるため、Fargateのタスクも途中でARM64に合わせた。一方、RDSはプライベートサブネットにあり手元からはつながらないため、テーブルの作成だけはVPCの中で起動したCloudShellから行った
- **可用性の確認でつまずいた**：タスクを止めて`/health`を呼び続けたところ、結果がすべて`000`(接続できない)になった。原因は障害ではなく、別のターミナルのタブで実行していて、ALBのアドレスを入れた変数`$ALB`が空だったこと。変数を設定し直して再実行し、すべて`200`を確認した

### 工夫したこと

- **CloudFormationで作った**：Step8のまとめで「手作業で構築している」ことをリスクに挙げた。今回はテンプレートにし、依存する順に4つのスタックに分けた。費用のため確認後に削除しても、コマンドで同じ構成を作り直せる
- **秘密情報をどこにも書かない**：DBのパスワードは、CloudFormationが作成時にParameter Storeから読み取る(動的参照)。接続文字列と`JWT_SECRET`は、タスク定義の「シークレット」でタスクに渡す。テンプレート・イメージ・GitHubのどこにも値が残らない
- **イメージのタグをコミットのIDにした**：`latest`ではなく`git rev-parse --short HEAD`をタグにし、どのコードが動いているかをすぐ特定できるようにした
- **増やすより減らすを慎重にした**：減らす側の判定(5分)と待ち時間(120秒)を、増やす側(2分・60秒)より長くし、一時的にアクセスが途切れただけで減らさないようにした
- **起動に失敗する版を自動で戻す**：デプロイサーキットブレーカーを有効にし、新しいイメージが起動に失敗し続けたら、前のタスク定義に自動で戻るようにした
- **共有アカウントでぶつからない名前**：リソース名とスタックのエクスポート名に`smatsumae-devops-camp-`をつけ、ほかの参加者のリソースと区別できるようにした

### 学んだこと

- Step8のまとめで挙げた「EC2の起動時にビルドするため、使えるようになるまで10分以上かかる」というリスクは、コンテナ化で解消できた。タスクを止めてから代わりのタスクが使えるようになるまで、約1分だった
- ECSは「クラスター(入れ物)」「タスク定義(コンテナの設計図)」「サービス(タスクをいくつ動かし続けるか)」の組み合わせで動く。Step9の`compose.yaml`に書いていた内容が、タスク定義とサービスに分かれて置き換わったと捉えると理解しやすかった
- サーバーを持たないFargateでも、ネットワークの設計(サブネット・セキュリティグループ・NAT)は自分で考える必要がある。タスクはパブリックIPを持たないため、ECRからのイメージの取得やParameter Storeの読み取りもNATゲートウェイを通ることを、構成図を描きながら整理できた
- 残っている課題として、NATゲートウェイは3aにしか置いていない。3aのAZが止まると、3cで新しく起動するタスクはイメージを取得できない(Step8と同じリスク)。費用とのトレードオフで、本番なら両方のAZに置くか、VPCエンドポイントを使う

## 付録: 構築手順と設定値

削除したあとに作り直せるよう、手順を残す。リソースはCloudFormationのテンプレート([infra/cloudformation/](../../infra/cloudformation/))で作り、コマンドは手元のMac(AWS CLIの認証設定済み)のターミナルで実行する。RDSにつなぐ必要があるテーブルの作成だけは、VPCの中で起動したCloudShellで行う。

### 方針

| 項目 | Step8 | Step10 |
|---|---|---|
| リージョン | 東京(ap-northeast-1) | 大阪(ap-northeast-3)。共有アカウントの東京リージョンは、ほかの参加者のVPCでVPCの上限(1リージョンあたり5つ)に達していて作れなかった。AZは3a・3cを使う |
| 作り方 | コンソールで1つずつ手作業 | CloudFormation。4つのスタックに分け、ターミナルから`aws cloudformation deploy`で作る |
| アプリを動かす場所 | EC2(Auto Scalingグループ) | ECS on Fargate(サービス) |
| アプリの準備 | EC2の起動時にユーザーデータでビルド | 手元のMacで一度だけビルドしてECRにpushし、起動時はイメージを取得するだけ |
| CPUの種類 | x86_64(t3.micro) | ARM64(Graviton)。Apple SiliconのMacでビルドしたイメージがそのまま動き、x86より安い |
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

- Macに、AWS CLI(`aws`コマンド)とDocker Desktopが入っていて、`aws sts get-caller-identity`で自分のアカウントが表示されること
- ターミナルでリポジトリのフォルダに移動し、リージョンを大阪に指定する

  ```bash
  cd ~/work/devops-camp
  export AWS_REGION=ap-northeast-3
  ```

`export`はそのターミナルのタブの中でだけ有効。新しいタブを開いたら、もう一度実行する(忘れると、AWS CLIの既定のリージョンに作られてしまう)。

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

コマンドは作成が終わるまで戻ってこない。待つ間にターミナルのタブをもう1つ開き、0の`cd`と`export`をしてから4を進める。

### 4. イメージをビルドしてECRにpushする

イメージのタグは、今のコミットのID(短い形)にする。どのコードから作ったイメージかが分かるようにするため。

```bash
TAG=$(git rev-parse --short HEAD)
REGISTRY=$(aws sts get-caller-identity --query Account --output text).dkr.ecr.ap-northeast-3.amazonaws.com
echo "$TAG"
aws ecr get-login-password | docker login --username AWS --password-stdin "$REGISTRY"

docker build -t "$REGISTRY/smatsumae-devops-camp-api:$TAG" .
docker push "$REGISTRY/smatsumae-devops-camp-api:$TAG"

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
