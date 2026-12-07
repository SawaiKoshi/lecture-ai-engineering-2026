# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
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
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`EZCY05QIE7HC1`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/1.1 401 Unauthorized`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行。`--filter-pattern` に `?Switching` を加えています）：

```text
2026-12-07T07:24:07.543000+00:00 2026/12/07/[$LATEST]c28409a300a04da8a89e9d11c61dd36a Using model: us.amazon.nova-lite-v1:0
2026-12-07T07:24:10.601000+00:00 2026/12/07/[$LATEST]c28409a300a04da8a89e9d11c61dd36a Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-07T07:24:12.310000+00:00 2026/12/07/[$LATEST]c28409a300a04da8a89e9d11c61dd36a Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話題があれば、ぜひ教えてください。日本語でお話しできるのを楽しみにしています。😊\n\n例えば、料理のレシピ、旅行先の情報、趣味のこと、勉強のアドバイスなど、どんなことでも構いませんよ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 72, "totalTokens": 74, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T07:24:12.312000+00:00 2026/12/07/[$LATEST]c28409a300a04da8a89e9d11c61dd36a REPORT RequestId: 2cc2a1cd-4329-496d-95a3-01192b37daaa	Duration: 6680.46 ms	Billed Duration: 7035 ms	Memory Size: 128 MB	Max Memory Used: 92 MB	Init Duration: 353.92 ms
```

- 気づき・疑問：
  - STEP 1 の `aws bedrock-runtime converse` は `ThrottlingException`（`Too many tokens per day`）になりました。アプリでも同じく自分のアカウントの Bedrock が使えず、ログに `Switching to the shared Bedrock role` が出て、共有のロール経由で回答が返りました。共有のロールは期限後に消えるので、自分のアカウントの Bedrock の枠が使えるようになるまでは、このアプリは期限後に 500 になるはずです。
  - plan では、作成だけ（36 to add）であること、Lambda に許可される操作が `bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream` と共有ロールへの `sts:AssumeRole` だけであることを確かめてから apply しました。ただし `bedrock:*` の `Resource` が `"*"` なので、本番ではモデルの ARN に絞るほうがよいと思いました。
  - 1 回目の質問は `Duration: 6680.46 ms`（`Init Duration: 353.92 ms` のコールドスタートと、共有ロールへの切り替えを含む）でした。`Using model` から `Switching` までに約 3 秒かかっており、自分のアカウントでの失敗（リトライを含む）を待つ時間が大きいと考えられます。
  - Codespaces ではなく、ローカルの Windows（Git Bash）で行いました。AWS CLI v2 はソースから venv にインストールし、`aws logs tail` は文字コード（cp932）で絵文字を出せずに失敗したため、`PYTHONUTF8=1` を付けて実行しました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い（plan を読んでから apply、画面でログインして質問、ログイン前の API が 401 になることの確認、Lambda のログの確認）、基礎の 4 項目（動作・公開範囲・構成・月額試算）を記録しました。公開範囲は、サインアップ・S3 への直接アクセス・CORS のプリフライトも実際に試して確かめました。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**（STEP 5 の手順 7 のログより）

  | 項目 | 値 |
  |---|---|
  | 時刻 | 2026-12-07 07:24:07〜07:24:12（UTC。日本時間 16:24） |
  | 使ったモデル | `us.amazon.nova-lite-v1:0`（自分のアカウントでは `ThrottlingException` のため、共有の Bedrock のロールに切り替えて呼び出し） |
  | トークン数 | 入力 2・出力 72（合計 74）。`stopReason` は `end_turn` |
  | 実行時間 | `Duration: 6680.46 ms`（課金 7035 ms）、`Init Duration: 353.92 ms`（コールドスタート）、メモリ 128 MB 中 92 MB 使用 |

  **公開範囲**

  | 対象 | 誰が使えるか | 確かめたこと |
  |---|---|---|
  | 画面の URL（CloudFront） | URL を知っていれば誰でも、画面のファイル（HTML・JS・CSS・`config.js`）を読めます。`config.js` には API の URL・ユーザープール ID・クライアント ID が入りますが、秘密の値ではありません | `curl` で 200 |
  | 画面ファイルの S3 バケット | 直接は誰も読めません（公開ブロック＋ CloudFront の OAC だけを許可するバケットポリシー） | S3 の URL に直接アクセスして 403 |
  | API（`POST /chat`） | Cognito でログインしたユーザー（ID トークンを持つ人）だけ。トークンがないと API Gateway が 401 を返し、Lambda は呼ばれません | ログインせずに `curl` で 401。ログにも出ないことを確認 |
  | API（`OPTIONS`） | 誰でも（CORS のプリフライト。MOCK の応答だけで、Lambda・Bedrock は呼ばれません） | `curl -X OPTIONS` で 204 |
  | サインアップ | 誰もできません（`allow_admin_create_user_only = true`）。ログインできるのは `allowed_emails` の 1 アドレスだけ | Cognito の `SignUp` API を直接呼んで `NotAuthorizedException: SignUp is not permitted for this user pool` |

  ログインしないとできないこと：チャットの質問（API 経由で Lambda・Bedrock を呼ぶこと）。ログインしなくても、画面の表示（ログイン画面まで）はできます。Lambda は API Gateway からしか呼べず（`aws_lambda_permission` の `source_arn` で `POST /chat` に限定）、Bedrock の料金がかかる呼び出しはログインした人に限られます。

  **構成**（`terraform state list` の 44 行。うち `data.` が 8 行、リソースが 36 個）

  | 役割 | AWS のサービス | 対応するリソース |
  |---|---|---|
  | 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`（＋ `data.aws_cloudfront_cache_policy.caching_optimized`、`data.aws_cloudfront_response_headers_policy.security_headers`） |
  | 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["assets/index-CcxwEGk7.css"]`、`aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]` |
  | 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
  | API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_method.options["chat"/"root"]`、`aws_api_gateway_integration.options[…]`、`aws_api_gateway_method_response.options[…]`、`aws_api_gateway_integration_response.options[…]`、`aws_api_gateway_gateway_response.cors["DEFAULT_4XX"/"DEFAULT_5XX"]`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` |
  | アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`（＋ `data.archive_file.chat_lambda`、`data.aws_iam_policy_document.lambda_assume_role`） |
  | 回答の生成 | Bedrock（Nova Lite） | `aws_iam_role_policy.chat_lambda_bedrock`（呼び出す権限と共有ロールの AssumeRole）と、`aws_lambda_function.chat` の環境変数 `MODEL_ID`。Bedrock 自体は Terraform のリソースではありません |
  | ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`（保持 7 日） |
  | （その他） | — | `data.aws_caller_identity.current`、`data.aws_region.current`、`data.aws_iam_policy_document.website_bucket`。state 用の S3 バケットは Terraform の外（`setup-state-bucket.sh`）で作成 |

  **月額試算**

  前提：
  - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回/月**
  - モデル：`us.amazon.nova-lite-v1:0`（`terraform output model_id`）。単価は AWS Pricing API（`aws pricing get-products --service-code AmazonBedrock`、us-east-1、オンデマンド）で確かめました：**入力 $0.00006 / 1K トークン、出力 $0.00024 / 1K トークン**（＝入力 $0.06・出力 $0.24 / 100 万トークン）
  - トークン数：ログの `usage` の実測（入力 2・出力 72）と、会話を続けて履歴が入力に入る場合の仮定（入力 500・出力 300）の 2 通りで計算

  | ケース | 1 回あたり | 月額（20,000 回） |
  |---|---|---|
  | A：実測（入力 2・出力 72） | 2/1000 × 0.00006 ＋ 72/1000 × 0.00024 = $0.00000012 ＋ $0.00001728 = **$0.0000174** | **約 $0.35** |
  | B：仮定（入力 500・出力 300） | 0.5 × 0.00006 ＋ 0.3 × 0.00024 = $0.00003 ＋ $0.000072 = **$0.000102** | **約 $2.04** |

  推論の月額は **約 $0.35〜$2（数十〜300 円程度）** です。出力の単価が入力の 4 倍なので、出力トークン数が費用を左右します。ただし、会話が長くなると履歴の分だけ入力が増え続けるため、履歴の長さに上限を付けないと入力側の費用が伸びます。

  推論以外（無料利用枠を引く前。単価は自分が調べた us-east-1 の公開価格で、AI の下調べを含むため、料金ページで要確認）：

  | サービス | 計算 | 月額 |
  |---|---|---|
  | Lambda | リクエスト 0.02M × $0.20/M ＝ $0.004、計算 0.125 GB × 7.035 秒 × 20,000 ＝ 17,588 GB 秒 × $0.0000166667 ＝ $0.29（実測のコールドスタート＋共有ロール切り替えの時間を全回に使った上限寄りの値） | 約 $0.30 |
  | API Gateway（REST） | 0.02M × $3.50/M | 約 $0.07 |
  | CloudFront | 画面の読み込み 100 人 × 20 日 ＝ 2,000 回 × 約 0.25 MB（gzip）＝ 0.5 GB × $0.085/GB ＋ リクエスト約 8,000 × $0.01/1万 | 約 $0.05 |
  | S3 | 保存 約 1.1 MB、CloudFront のキャッシュから外れたときの GET だけ | $0.01 未満 |
  | Cognito（Lite） | 月間アクティブユーザー 100 × $0.0055 | 約 $0.55 |
  | CloudWatch Logs | 1 回あたり約 1.5 KB（Bedrock の応答をそのままログに出すため）× 20,000 ＝ 30 MB × $0.50/GB | 約 $0.02 |
  | 合計（推論以外） | | **約 $1.0** |

  全体では月 **約 $1.4〜$3** の見込みです。無料利用枠（Lambda の 100 万リクエスト・40 万 GB 秒、Cognito Lite の 10,000 MAU、CloudFront の 1 TB など）の条件は別に確かめる必要があり、これらが使える場合は推論の分がほぼ全体になります。なお、演習のように共有の Bedrock に切り替わっている間の推論の料金は、運営のアカウントにかかります。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）に、ツールのインストール、plan・apply・`curl`・ログ取得のコマンドの実行、公開範囲の確認（サインアップ・S3 直接・OPTIONS）、AWS Pricing API での単価の取得、月額試算の計算、この answer.md の下書きを行わせました。
  - 自分で行った・確かめたこと：AWS の SSO ログインの承認、招待メールの仮パスワードでの画面へのログインとパスワードの変更、画面での質問と回答の表示の確認。plan・apply・`curl`・ログは、コマンドの出力をそのまま（アカウント ID・メールアドレスを `<ACCOUNT_ID>`・`<EMAIL>` に伏せて）貼っています。
- 気づき・疑問：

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
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
