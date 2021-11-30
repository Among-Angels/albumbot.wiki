# AWS

## ログイン

https://354383961477.signin.aws.amazon.com/console

## 使用サービス一覧
- CloudFormation(IaCのサービス。いずれTerraformで書いてみたい)
- ECS(Dockerコンテナオーケストレーションサービス。コンテナ実行環境をEC2かAWSマネージドなFargateかで選択できる。今回はFargateを使用)
- ECR(Dockerコンテナイメージのリポジトリ。AWS版DockerHubみたいなやつ)
- DynamoDB(NoSQLデータベース)
  - サイドメニューから”項目”をクリックしてAlbumsテーブルを選択すればUIからでもデータベースを操作できる
- SystemManager(いろいろな機能があるが、今回はDISCORD_TOKENを暗号化して保存するためにParameterStoreを使用)
- KMS(暗号鍵を扱うサービス。上記のDISCORD_TOKEN暗号化用に使用)
- VPC(ECSの実行環境である仮想プライベート空間。設定は特に何もしていない)
- S3(CloudFormationのテンプレートを保存している)
- CodePipeline(CI/CDを実現するサービス。実行環境をEC2からFargateに変えてまだ対応させてないので後々作ります...)
