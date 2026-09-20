# 『まぎありうむ』インフラ

個人ブログ『まぎありうむ』のインフラ用リポジトリです。

## システム構成図

![システム構成図](./システム構成図.svg)

※編集用のdraw.ioファイル: [architecture.drawio](./システム構成図.drawio)

### 補足

１．上記システム構成図は全体構成を把握するための概略図です。そのため、実際のシステムにおけるサービス間の関係や構成とは異なる場合があります。

２．上図のうち、インフラリポジトリでは下記リソースをデプロイ・管理します。

- S3
- DynamoDB
- ParameterStore
- Cognito
- IAM

※上記以外のリソースについては、別リポジトリで管理・デプロイしています。

## AWS SSM ParameterStoreに登録するパラメータ一覧

| パラメータ名                                                   | 用途                                                                     |
| -------------------------------------------------------------- | ------------------------------------------------------------------------ |
| /magiarium/{Environment}/cognito/id-pool-id                    | インフラスタック、クライアント、APIから参照                              |
| /magiarium/{Environment}/cognito/user-pool-client-id           | インフラスタック、クライアント、APIから参照                              |
| /magiarium/{Environment}/cognito/user-pool-id                  | インフラスタック、クライアント、APIから参照                              |
| /magiarium/{Environment}/cognito/user-pool-provider-identifier | インフラスタックから参照し、Cognito管理者グループの作成に使用            |
| /magiarium/{Environment}/config/cors                           | インフラスタック、APIから参照                                            |
| /magiarium/{Environment}/database/table-arn                    | インフラスタック、APIから参照                                            |
| /magiarium/{Environment}/database/table-name                   | インフラスタック、APIから参照                                            |
| /magiarium/{Environment}/identity/api-admin-role-arn           | インフラスタックから参照し、Cognito認証およびIAMポリシーのアタッチに使用 |
| /magiarium/{Environment}/identity/api-admin-role-name          | インフラスタックから参照し、Cognito認証およびIAMポリシーのアタッチに使用 |
| /magiarium/{Environment}/identity/api-user-role-arn            | インフラスタックから参照し、Cognito認証およびIAMポリシーのアタッチに使用 |
| /magiarium/{Environment}/identity/api-user-role-name           | インフラスタックから参照し、Cognito認証およびIAMポリシーのアタッチに使用 |
| /magiarium/{Environment}/identity/client-admin-role-arn        | インフラスタックから参照し、Cognito認証およびIAMポリシーのアタッチに使用 |
| /magiarium/{Environment}/identity/client-admin-role-name       | インフラスタックから参照し、Cognito認証およびIAMポリシーのアタッチに使用 |
| /magiarium/{Environment}/identity/client-user-role-arn         | インフラスタックから参照し、Cognito認証およびIAMポリシーのアタッチに使用 |
| /magiarium/{Environment}/identity/client-user-role-name        | インフラスタックから参照し、Cognito認証およびIAMポリシーのアタッチに使用 |
| /magiarium/{Environment}/storage/bucket-arn                    | インフラスタック、クライアント、APIから参照                              |
| /magiarium/{Environment}/storage/bucket-name                   | インフラスタック、クライアント、APIから参照                              |
| /magiarium/${Environment}/domain/hosted-zone-name              | インフラスタック、クライアント、APIから参照                              |
| /magiarium/${Environment}/domain/hosted-zone-id                | インフラスタック、クライアント、APIから参照                              |

※．パラメータの`{Environment}`は`dev`または`prod`
※．上記はデプロイ時に自動登録

## スタック一覧

| スタック名                              | 用途                                 | 備考                                                                                                                |
| --------------------------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| magiarium-infra-XXX                     | 各ネストスタックを定義した親スタック |                                                                                                                     |
| magiarium-infra-XXX-DatabaseStack       | データベース(DynamoDB)定義スタック   | DynamoDBはRetain設定のため、スタックを削除してもリソースが残る                                                      |
| magiarium-infra-XXX-IdentityPolicyStack | IAM Policy定義スタック               |                                                                                                                     |
| magiarium-infra-XXX-IdentityRoleStack   | IAM Role定義スタック                 |                                                                                                                     |
| magiarium-infra-XXX-AuthStack           | 認証系（Cognito）定義スタック        | ユーザープールおよびIDプールはRetains設定のため、リソースを削除してもリソースが残る                                 |
| magiarium-infra-XXX-StorageStack        | ストレージ系(S3バケット)定義スタック | ・S3バケットはReatin設定のため、スタックを削除してもリソースが残る<br>・PROD環境のみ、CDNとしてCloudFrontを設定する |

## セットアップ

1.リポジトリをクローンする

```bash
git clone https://github.com/magiarium/magiarium-infra.git
```

2.AWS CLIをインストール
実際の手順は[公式ドキュメント](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)を参照。

3.AWS CLIの認証を設定
下記コマンドで、デプロイ対象のAWSアカウントで認証出来ていることを確認してください。（リソース作成のため、PowerUserAccess + IAMFullAccess相当の権限を与えてください）

```bash
aws sts get-caller-identity
```

4.AWS SAMをインストール
実際の手順は[公式ドキュメント](https://docs.aws.amazon.com/ja_jp/serverless-application-model/latest/developerguide/serverless-getting-started.html)を参照。

5.必要に応じてIDEに拡張機能をインストールする(下記はVSCodeの場合)

| 拡張機能名  | 用途                        |
| ----------- | --------------------------- |
| YAML        | template.yamlの編集時に利用 |
| AWS Toolkit | template.yamlの編集時に利用 |

6.samconfig.tomlの`CHANGE ME`を各自の環境に合わせて修正する ※修正後に`CHANGE ME`コメントはすべて削除してください。`CHANGE ME`が残っていると`sam validate`でエラーが発生します。

## デプロイ

### バリデート（※1）

```bash
npm run validate
```

### ビルド

```bash
npm run build

```

### DEV環境デプロイ (※2)

```bash
npm run deploy:dev
```

### 本番環境デプロイ (※2)

```bash
npm run deploy:prod
```

※１．デプロイ時にエラーが発生しないことを保証するわけではありません。

※２．`deploy:dev` / `deploy:prod` は、デプロイ前に `validate` および `build` を実行します。また、デプロイにはAWS SAM CLIの`sam deploy`を使用し、各環境のデプロイ設定は`samconfig.toml`で管理しています。

## デプロイに失敗した場合

デプロイに失敗した場合でも、`DeletionPolicy: Retain` が設定されたリソースは削除されません。<br>
そのためROLLBACK_COMPLETE後にスタックを削除して再デプロイすると、既存リソースと名前競合によるエラーが発生します。<br>
初回登録時であれば対象リソースを削除しても問題ありませんが、運用開始後は既存リソースを再利用する場合はCloudFormationへのインポート等が必要になるため、リソースを手動で削除しないでください。

## 関連リポジトリ

- [『まぎありうむ』API用リポジトリ](https://github.com/magiarium/magiarium-api)
- [『まぎありうむ』クライアント用リポジトリ](https://github.com/magiarium/magiarium-client)

## 参考

[AWS リファレンス](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/TemplateReference/aws-template-resource-type-ref.html)
