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
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E1WJAIGAZXT7P6`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T03:46:31.891000+00:00 2026/12/07/[$LATEST]5018a1a713444a879c9f2968b320c50a Using model: us.amazon.nova-lite-v1:0
2026-12-07T03:46:33.004000+00:00 2026/12/07/[$LATEST]5018a1a713444a879c9f2968b320c50a Bedrock response: {"output": {"message": {"content": [{"text": "私はAIアシスタントです。様々な質問に答え、情報を提供し、話し相手になることができます。あなたが何か質問や話したいことがあれば、遠慮なく私に尋ねてください。例えば、特定のトピックについての情報、アドバイス、一般的な知識、趣味や娯楽についての話題など、何でもお手伝いします。何か具体的な質問がありますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 94, "totalTokens": 96, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T03:46:33.013000+00:00 2026/12/07/[$LATEST]5018a1a713444a879c9f2968b320c50a REPORT RequestId: 9501e45a-196e-47ae-9d57-003430f609ca	Duration: 2919.81 ms	Billed Duration: 3214 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 293.29 ms
```

- 気づき・疑問：AWS は使った分だけ料金がかかる従量制なので、使うときは使い、使わないときは止める（不要なリソースは片付ける）ことを意識したいと思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装まで（基礎・実装）
- やったこと：演習でデプロイしたアプリについて、ログ・Terraform の設定・`terraform state list`・Cognito のユーザープールと CloudTrail を確認し、基礎の記録（動作・公開範囲・構成・月額試算）を書いた。実装では `terraform.tfvars` の `model_id` を Nova Lite から Nova Micro に変え、plan で差分を読んでから apply し、同じ「こんにちは」で前後を比べたあと、元に戻して plan・apply した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**：2026-12-07 03:46:31（UTC）に画面から質問を 1 回送り、Lambda のログで確認した
    - 使ったモデル：`us.amazon.nova-lite-v1:0`（`Using model:` の行。`terraform output model_id` とも一致）
    - トークン数：入力 2・出力 94（合計 96）、`stopReason` は `end_turn`（途中で打ち切られていない）
    - 実行時間：Duration 2919.81 ms（課金 3214 ms）、初回起動のため Init Duration 293.29 ms、メモリ 128 MB 中 90 MB 使用
  - **公開範囲**：
    - 画面の URL（CloudFront）：誰でも開ける。HTTPS にリダイレクトされる。S3 バケットはパブリックアクセスをブロックし、CloudFront（OAC）経由でしか読めない
    - API（API Gateway の `POST /chat`）：Cognito のトークンが必要（`authorization = "COGNITO_USER_POOLS"`）。ログイン前に叩くと `HTTP/2 401` になることを STEP 5 で確認。CORS の `OPTIONS` だけは認証なし
    - サインアップ：`allow_admin_create_user_only = true` のため画面からは登録できず、`allowed_emails` に書いたアドレス（Terraform が作るユーザー）だけがログインできる
    - AWS 側でも確認：コンソールで Cognito のユーザープール（`simplechat-user-pool`）を開き、登録ユーザーは自分 1 人（確認済み・有効）だった。CloudTrail のイベント履歴（イベントソース `cognito-idp.amazonaws.com`）では、ログインの記録（`InitiateAuth`・`RespondToAuthChallenge`）は自分の初回ログインのときだけだった
    - ログインしないとできないこと：チャットの質問（Lambda・Bedrock の呼び出し）。画面の表示自体はできるが、使えない
  - **構成**（`terraform state list` の結果を役割ごとに対応づけ）：
    | 役割 | リソース |
    |---|---|
    | 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`・`config_js`・`frontend["assets/..."]`（js・css） |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `aws_api_gateway_method/integration/..._response.options[...]`・`aws_api_gateway_gateway_response.cors[...]` |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | 回答の生成（Bedrock を呼ぶ権限） | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock 自体は Terraform で作るリソースではなく、モデル ID は Lambda の環境変数で渡す） |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |
  - **月額試算**（推論＝Bedrock 分のみ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回/月**
    - 単価：Nova Lite（us-east-1、オンデマンド）入力 $0.00006 / 1K トークン、出力 $0.00024 / 1K トークン（AWS Pricing API `aws pricing get-products --service-code AmazonBedrock` で確認。料金ページの値と同じ）
    - ① ログの実測値（入力 2・出力 94）で計算：20,000 ×（2 × 0.00006/1000 ＋ 94 × 0.00024/1000）= 20,000 × $0.00002268 ≒ **$0.45/月**
    - ② 実際は会話を続けるとそれまでの会話も入力に入るので、入力 500・出力 200 と仮定：20,000 ×（500 × 0.00006/1000 ＋ 200 × 0.00024/1000）= 20,000 × $0.000078 ≒ **$1.56/月**
    - 出力の単価が入力の 4 倍なので、短い質問では出力トークンが料金の大半を占める。会話が長くなると入力の割合が増える
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs は利用量に応じて別にかかる（この試算には含めていない。無料利用枠の条件は別途確認）
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude Code）を使った箇所：進め方の相談、`terraform state list`・Pricing API・CloudTrail・Lambda のログを取るコマンドの実行、plan・apply の実行（apply は毎回自分が承認した）、記録の下書き
  - 自分で確かめた範囲：plan の差分を読んで apply を判断した。AWS コンソールで Cognito のユーザープール（登録ユーザーが自分 1 人であること）を確認した。画面から質問を送って動作を確かめた
- 気づき・疑問：モデルによって応答時間が変わる。同じ「こんにちは」で、Bedrock の応答待ちは Nova Lite が約 0.88 秒、Nova Micro が約 0.72 秒で、Micro のほうが短かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` → `us.amazon.nova-micro-v1:0` に変更。チャットの短いあいさつ程度なら軽いモデルで足りるか、料金（Micro は入力 $0.000035・出力 $0.00014 / 1K トークンで Lite の約 6 割）と応答速度を比べるため。変更前に、`lambda.tf` で値が Lambda の環境変数 `MODEL_ID` に渡るだけであること、IAM の Bedrock 権限が `resources = ["*"]` でモデルを限定していないこと、`index.py` のリクエストが Nova 形式なので Micro でもそのまま使えることを確認した
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.` 変わるのは `aws_lambda_function.chat` のみ（update in-place）で、`environment.variables` の `"MODEL_ID" = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"`。Outputs の `model_id` も同様に変わる。S3・CloudFront の削除や置き換えはないことを確認してから apply した。apply 後、`aws lambda get-function-configuration` で `MODEL_ID` が `us.amazon.nova-micro-v1:0` になったことを確認
- 変更の前後の結果（同じ質問での違い）：入力を「こんにちは」に固定し、どちらも新しい会話の 1 回目（会話履歴なし）・Lambda の初回起動（Init あり）の条件で比較
  | | 変更前（Nova Lite） | 変更後（Nova Micro） |
  |---|---|---|
  | `Using model:` | `us.amazon.nova-lite-v1:0` | `us.amazon.nova-micro-v1:0` |
  | 入力 / 出力トークン | 2 / 33 | 2 / 30 |
  | Lambda の Duration | 2728.50 ms | 2441.56 ms |
  | Bedrock の応答待ち（`Using model:` と `Bedrock response:` の時刻差） | 約 0.88 秒 | 約 0.72 秒 |
  | 応答 | 「こんにちは！今日はどんなお手伝いができますか？質問があれば、遠慮なく聞いてくださいね。元気に過ごせていますか？」 | 「こんにちは！今日はどんなことを話したいですか？質問があれば何でも聞いてください。お手伝いできることがあれば教えてください。」 |
  - ログの `Using model:` が切り替わり、plan どおり環境変数だけで接続先モデルが変わったことを確認できた
  - 同じ入力で、入力トークンは同じ 2、出力は Micro が 3 トークン少ない。応答の内容・質に目立った差はなく、あいさつ程度なら Micro で足りる。料金は同じトークン数なら Micro が約 6 割
  - Bedrock の応答待ちは Micro のほうがやや短い（約 0.16 秒）。ただし Lambda 全体の時間は約 2.4〜2.7 秒の大半が初回起動とクライアント作成で、モデルの差より大きい（参考：Lite で同じ会話を続けた 2 回目は、起動済みのため Duration 563.72 ms、入力は会話履歴を含めて 40 トークンに増えた）。1 回ずつの比較なので、速度の差が意味のあるものかは言えない
- 戻し方と、戻した結果：`terraform.tfvars` は Git の管理外なので `git restore` は使えず、`model_id` を手で `us.amazon.nova-lite-v1:0` に書き直した（変更前に取っておいたコピーと比べ、ファイル全体が元どおりであることを確認）。`terraform plan -out=day7.tfplan` で差分が `aws_lambda_function.chat` の `"MODEL_ID" = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"` だけ（`Plan: 0 to add, 1 to change, 0 to destroy.`）であることを確かめてから `terraform apply day7.tfplan` で適用し、`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` となった。`aws lambda get-function-configuration` で `MODEL_ID` が `us.amazon.nova-lite-v1:0` に戻ったことを確認した。（入力を「こんにちは」にそろえて比べ直すため、同じ手順で Micro への変更と Lite への戻しをもう一度行い、どちらも同じ plan・`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.` だった。）1 回目に戻したあと（16:23）に「こんにちは」を送り、ログの `Using model:` が `us.amazon.nova-lite-v1:0` であることも確認した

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

- 片付けの状況：済（2026-12-07）
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（`terraform plan -destroy -out=...` で削除対象が 36 個であることを確かめてから、保存した plan を `terraform apply` で適用したため、表示は `Destroy complete!` ではなくこの形になった。適用後 `terraform state list` のリソースは 0）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`delete-state-bucket.sh` は、バケット名を入力したあと `aws: [ERROR]: An error occurred (ParamValidation): Bad value for --query Objects: Versions[].Key: Key: ...` で止まった（Mac 標準の bash 3.2 が、`"$( ... )"` の中のバッククォートを含む `--query` を正しく解釈できず、`{...}` がカンマで分割されたため。バケットは削除されていなかった）。同じ処理（`list-object-versions` → `delete-objects` を Versions・DeleteMarkers の順に実行 → `delete-bucket` → `backend.hcl` の削除）を zsh で手で実行し、最後の行は `バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（バージョン 22 件・削除マーカー 13 件を削除）
- 残っていないことの確認：CLI で S3（`simplechat` で始まるバケット）・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs（`/aws/lambda/simplechat`）・IAM ロールを確認し、どれも 0 件だった
