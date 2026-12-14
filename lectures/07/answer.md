# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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
```

- STEP 4 の apply の最後の行：
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
cloudfront_distribution_id = "E3QSISOQXZ0PNB"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14T04:04:22.334000+00:00 2026/12/14/[$LATEST]6d84fcfc29cc44298b59837955e5dc21 Using model: us.amazon.nova-lite-v1:0
2026-12-14T04:04:24.695000+00:00 2026/12/14/[$LATEST]6d84fcfc29cc44298b59837955e5dc21 Bedrock response: {"output": {"message": {"content": [{"text": "「Bedrock」という言葉は、アメリカ人にとっていくつかの異なる意味を持ち得ます。以下に主な意味をいくつか挙げます：\n\n1. **地質学的用語**：最も直接的な意味は地質学的な用語で、「基盤岩」や「基盤層」を指します。これは、地表の下にある安定した岩層のことを指します。この意味は特に地質学者や地球科学者によってよく使用されます。\n\n2. **比喩的な意味**：比喩的に使うと、「bedrock」は信念や価値観の基盤を指します。例えば、「the bedrock of our democracy」といった使い方で、民主主義の基盤となる基本的な原則や信念を表します。\n\n3. **ポップカルチャー**：「Bedrock」という言葉は、1970年代のアメリカのアニメ「The Flintstones」のテーマソングでも使用されています。この曲では、「Bedrock」は架空の石器時代の町の名前として使われています。\n\nこれらの意味がアメリカ人にとっての一般的な理解です。文脈に応じて、これらのいずれかの意味が想起されるでしょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 28, "outputTokens": 258, "totalTokens": 286, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T04:04:24.713000+00:00 2026/12/14/[$LATEST]6d84fcfc29cc44298b59837955e5dc21 REPORT RequestId: 30780907-356d-47a0-a842-20b12dbcc0b7    Duration: 4110.00 ms    Billed Duration: 4441 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 330.25 ms
```

- 参考：terraform state list の実行結果
```text
data.archive_file.chat_lambda
data.aws_caller_identity.current
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
data.aws_iam_policy_document.chat_lambda_bedrock
data.aws_iam_policy_document.lambda_assume_role
data.aws_iam_policy_document.website_bucket
data.aws_region.current
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
aws_cloudwatch_log_group.chat_lambda
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
aws_iam_role.chat_lambda
aws_iam_role_policy.chat_lambda_bedrock
aws_iam_role_policy_attachment.chat_lambda_basic
aws_lambda_function.chat
aws_lambda_permission.api_gateway
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
```
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
  - 基礎
- やったこと：
  - 基礎：初回デプロイを完了し、動作を確かめる
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - 時刻: 2026-12-14T04:04:22.334000+00:00
    - 使ったモデル: us.amazon.nova-lite-v1:0
    - トークン数: "inputTokens": 28, "outputTokens": 258, "totalTokens": 286
  - 実行時間
    - Duration: 4110.00 ms（Init Duration: 330.25 ms、Billed Duration: 4441 ms）
  - 公開範囲
    - 画面の URL（CloudFront）と API（API Gateway）はインターネット公開
    - サインアップは無効化（画面からの新規登録不可）
    - ログインできるのは terraform.tfvars の allowed_emails に事前登録したユーザーのみ
    - ログインしないとチャット画面は使えず、API を直接呼んでも 401（認証エラー）が返る
    - 構成
    - 画面の配信（CDN）：Amazon CloudFront
      - aws_cloudfront_distribution
      - aws_cloudfront_origin_access_control
    - 画面ファイルの保存：Amazon S3
      - aws_s3_bucket
      - aws_s3_object
      - aws_s3_bucket_cors_configuration
      - aws_s3_bucket_policy
      - aws_s3_bucket_public_access_block
    - 利用者の認証：Amazon Cognito
      - aws_cognito_user
      - aws_cognito_user_pool
      - aws_cognito_user_pool_client
    - API の入口：Amazon API Gateway
      - aws_api_gateway_authorizer
      - aws_api_gateway_deployment
      - aws_api_gateway_gateway_response
      - aws_api_gateway_integration
      - aws_api_gateway_integration_response
      - aws_api_gateway_method
      - aws_api_gateway_method_response
      - aws_api_gateway_resource
      - aws_api_gateway_rest_api
      - aws_api_gateway_stage
    - アプリの処理：AWS Lambda（Python）
      - aws_lambda_function
      - aws_lambda_permission
      - aws_iam_role.chat_lambda
    - 回答の生成：Amazon Bedrock（Amazon Nova Lite）
      - data.aws_iam_policy_document.chat_lambda_bedrock
      - aws_iam_role_policy.chat_lambda_bedrock
    - ログ：Amazon CloudWatch Logs
      - aws_cloudwatch_log_group
      - aws_iam_role_policy_attachment.chat_lambda_basic
  - 月額試算
   - 1 か月の質問数を、利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回と仮定
   - 1 回あたりの入力・出力のトークン数をそれぞれ、30、300 と仮定
   - 使ったモデル（us.amazon.nova-lite-v1:0）の入力・出力の単価は、それぞれ100万トークン当たり、0.06、0.24 USD
   - 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価) = 20000 * (30 * 0.06 + 300 * 0.24) / 1000000 = 1.476 USD
- AI ツールを使った箇所と、自分で確かめた範囲：
  - 基礎: 回答を自分で考えて、単価誤りやスペルミスなど提出前の回答チェックに AI を使用した
- 気づき・疑問：
1. Bedrockを使うと簡単にAIチャットアプリが構築できることが分かった。
2. AIモデルの利用には料金がかかるので、料金が月額予算を超えないように課金状況をチェックして上限に近づいたらアラートを出す仕組みが必要だと分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
  - 後で行う（予定の時期：12月31日）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
