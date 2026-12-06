
# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は記載しない。 -->

- STEP 3 の plan の最後の行：

  `Plan: 36 to add, 0 to change, 0 to destroy.`

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

- STEP 4 の apply の最後の行：

  `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`

- STEP 4 の `cloudfront_distribution_id`：

  【要記入：terraform output -raw cloudfront_distribution_id の結果】

- STEP 5 のログイン前の API の結果（curl の1行目）：

  `HTTP/2 401`

- STEP 5 の Lambda のログ：

```text
Using model: us.amazon.nova-lite-v1:0

Bedrock response:
  stopReason: end_turn
  inputTokens: 6
  outputTokens: 357
  totalTokens: 363

REPORT:
  Duration: 3910.09 ms
  Billed Duration: 4271 ms
  Memory Size: 128 MB
  Max Memory Used: 90 MB
  Init Duration: 359.91 ms
```

- 気づき・疑問：

  Terraformによる初回デプロイを実施し、36件のAWSリソースを作成した。
  planで作成対象を確認してからapplyを実行する重要性を理解した。

  また、CloudWatch LogsからLambdaがAmazon BedrockのNova Liteを
  呼び出し、正常に回答を生成していることを確認できた。

  未認証のAPIアクセスに対してHTTP 401が返され、
  認証によってAPIが保護されていることも確認した。

  Lambdaの実行時間やメモリ使用量、LLMのトークン消費量を
  ログから調査できる点が印象的だった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで記録する。 -->

- どこまで進んだか：基礎（初回デプロイ・ログ確認まで完了）

- やったこと：

  1. AWS SSOによる認証とStudentロールの確認
  2. Terraform state保存用S3バケットの準備
  3. Reactフロントエンドのビルド
  4. Terraformの初期化、検証、planの確認
  5. 36件のAWSリソースの初回デプロイ
  6. Amazon BedrockのNova Liteによる回答生成の確認
  7. CloudWatch LogsによるLambda実行結果の確認
  8. 未認証APIへのアクセスがHTTP 401になることの確認

- 基礎の記録（動作・公開範囲・構成・月額試算）：

  ### 動作確認

  - 使用モデル：Amazon Nova Lite
  - モデルID：`us.amazon.nova-lite-v1:0`
  - Bedrockの応答：正常終了
  - 入力トークン数：6
  - 出力トークン数：357
  - Lambda実行時間：3910.09ms
  - Lambda最大メモリ使用量：90MB
  - 未認証APIへのアクセス：HTTP 401
  - ブラウザでのログイン・チャット操作：【要記入】

  ### 公開範囲

  - Web画面はCloudFront経由で配信する構成
  - Cognitoによる利用者認証を使用
  - 利用を許可するメールアドレスはTerraformで指定
  - APIは未認証アクセスを拒否することを確認
  - APIへの未認証リクエストはHTTP 401を返した

  ### AWS構成

  - Amazon CloudFront：フロントエンドの配信
  - Amazon S3：画面ファイルとTerraform stateの保存
  - Amazon Cognito：ユーザー認証
  - Amazon API Gateway：APIの入口
  - AWS Lambda：チャットAPIの処理
  - Amazon Bedrock：LLMによる回答生成
  - Amazon CloudWatch Logs：実行ログの記録

  ### 月額費用の試算

  月間質問回数を1,000回と仮定する。

  実測値から、月間使用量を以下のように見積もった。

  - 入力トークン数：6,000
  - 出力トークン数：357,000
  - Lambda実行時間：約3,910秒
  - Lambdaメモリ割当：128MB

  講義資料記載のAmazon Nova Liteの単価を使用する。

  - 入力：100万トークン当たり0.06 USD
  - 出力：100万トークン当たり0.24 USD

  Bedrock推論料金：

  - 入力：0.006 × 0.06 = 0.00036 USD
  - 出力：0.357 × 0.24 = 0.08568 USD
  - 合計：0.08604 USD／月

  ※上記はBedrock推論部分のみの概算。
  Lambda、API Gateway、CloudFront、S3などの料金は別途必要。
  無料枠や実際のリージョン別単価も考慮する必要がある。

- AIツールを使った箇所と、自分で確かめた範囲：

  ChatGPTを利用して演習手順の整理、コマンドの確認、
  実行結果の解釈、提出内容の文章化を行った。

  AWS認証、Terraformによるデプロイ、Bedrockの呼び出し、
  CloudWatch Logsの取得、HTTP 401の確認は
  自分のCodespacesとAWS環境で実行した。

- 気づき・疑問：

  Terraformを使用することで複数のAWSサービスを
  一括して構築できることを実感した。

  特に、planで変更内容を事前確認でき、
  applyによって計画した構成を反映できる点が重要だと感じた。

  また、LLMの利用料金だけでなく、
  Web配信・API・処理時間・ログ保存など、
  システム全体の費用を考える必要があると理解した。

### 実装 の記録

<!-- 実装まで進んだら記入する。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1まで進んだら記入する。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambdaのログなど）：
- 元に戻した結果：

### 発展2 の記録

<!-- 発展2まで進んだら記入する。 -->

- 2-1 判断の基準：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行：
- 2-1 カナリアの結果：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- AWSリソースの削除後に記録する。 -->

- 片付けの状況：後で行う（予定の時期：【要記入】）
- `terraform destroy` の最後の行：
- state用バケットの削除：
