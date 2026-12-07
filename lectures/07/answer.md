# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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
            + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
            + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
        }
    }

    + ephemeral_storage (known after apply)
    + logging_config (known after apply)
    + tracing_config (known after apply)
}
```

- STEP 4 の apply の最後の行：

- STEP 4 の `cloudfront_distribution_id`：
E17QFVQ23SHQFU

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401

- STEP 5 の Lambda のログ：

```text
2026-12-07T06:01:26.367000+00:00 2026/12/07/[$LATEST]45eb9256f0374cf399f6bacdd46d4add Using model: us.amazon.nova-lite-v1:0
2026-12-07T06:01:31.988000+00:00 2026/12/07/[$LATEST]45eb9256f0374cf399f6bacdd46d4add Bedrock response: {"output": {"message": {"content": [{"text": "日本は国家であり、その首都は東京です。東京は政令指定都市であり、日本の政治、経済、文化の中心地として機能しています。東京都庁が東京の行政を担当し、首相官邸と国会議事堂も東京に位置しています。東京は世界有数の大都市であり、人口、経済規模、文化的影響力において世界トップクラスです。\n\n東京は13の特別区（例えば、渋谷区、新宿区、中央区など）と多様な地域で構成されています。東京は世界的な金融センターであり、東京証券取引所は世界最大級の証券取引所の一つです。また、東京は観光地としても知られており、歴史的な寺院や神社、現代的な建築物、そして独特の文化体験を楽しむことができます。\n\n東京はまた、交通の便が非常に良く、世界的に高度に発達した公共交通網を持っています。東京地下鉄（東京メトロ）や東日本旅客鉄道（JR東日本）のネットワークは、市内および近隣地域へのアクセスを容易にしています。さらに、成田国際空港と羽田空港の2つの主要空港が東京の国際的なハブとなっています。\n\n東京は、日本国内外から多くの人々を引き付ける魅力的な都市であり、その多様性と活力が世界中で知られています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 305, "totalTokens": 312, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T06:01:31.990000+00:00 2026/12/07/[$LATEST]45eb9256f0374cf399f6bacdd46d4add REPORT RequestId: 414eb6bc-c5d5-4e21-8b06-30f3efd64bf1  Duration: 7510.04 ms    Billed Duration: 7928 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 417.26 ms
```

- 気づき・疑問：

Terraformを利用することで、複数のAWSサービスを一括で構築できることを学んだ。また、applyの前にplanを確認することで、意図しないリソースの変更や削除を防げることが分かった。認証されていない状態でAPIを呼び出すと401が返されたため、認証機能が正常に動作していることも確認できた。

## 宿題

- どこまで進んだか：基礎

- やったこと：

Terraformを用いてAWS上にチャットアプリをデプロイした。実際にログインして質問を送信し、AIから回答が返ることを確認した。また、未認証状態でのAPIアクセスの拒否や、CloudWatch Logsを用いた実行ログの確認を行った。

- 基礎の記録：

### 動作

・実行日時：2026年12月7日15時01分頃（日本時間）
・使用モデル：Amazon Nova Lite
・モデルID：us.amazon.nova-lite-v1:0
・入力トークン数：7
・出力トークン数：305
・合計トークン数：312
・実行時間：7510.04 ms
・課金対象実行時間：7928 ms
・メモリ設定：128 MB
・最大メモリ使用量：92 MB
・初期化時間：417.26 ms

### 公開範囲

チャットアプリの画面はURLを知っていればアクセスできるが、チャット機能を利用するにはCognitoによる認証が必要である。登録したメールアドレスのみログイン可能であり、一般利用者による新規登録はできない設定となっている。認証情報を付けずにAPIへアクセスしたところ、HTTP 401が返された。

### 構成

| 役割 | AWSサービス |
|---|---|
| 画面の配信 | Amazon CloudFront |
| 画面ファイルの保存 | Amazon S3 |
| 利用者の認証 | Amazon Cognito |
| APIの入口 | Amazon API Gateway |
| アプリケーションの処理 | AWS Lambda |
| AIによる回答生成 | Amazon Bedrock |
| 実行ログの管理 | Amazon CloudWatch Logs |
| Terraformのstateの保存 | Amazon S3 |

### 月額試算

利用者100人が1日10回、月20日間利用すると仮定する。

月間質問数：
100 × 10 × 20 = 20,000回

実行ログから、1回あたりのトークン数を入力7、出力305と仮定する。

Amazon Nova Liteの単価：
・入力100万トークンあたり：0.06ドル
・出力100万トークンあたり：0.24ドル

入力の月額：
20,000 × 7 × 0.06 / 1,000,000
= 0.0084ドル

出力の月額：
20,000 × 305 × 0.24 / 1,000,000
= 1.464ドル

合計：
0.0084 + 1.464 = 1.4724ドル

したがって、推論にかかる月額費用は約1.47ドルと試算できる。無料利用枠は考慮していない。また、LambdaやS3、API Gatewayなどの利用料金は含んでいない。会話履歴や回答の長さによっても費用は変動すると考えられる。

参考：https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：

ChatGPTを利用してAWS CLIの設定方法やTerraformの実行手順、エラーの原因を確認した。実際のAWSへのログイン、設定ファイルの編集、コマンドの実行、デプロイ、チャットアプリの動作確認、ログの取得は自分で行った。

- 気づき・疑問：

最初にBedrockを直接呼び出した際には、トークンの利用上限に関するエラーが発生したが、デプロイ後のアプリでは回答が返された。共有Bedrockへの切り替え機能など、障害に備えた仕組みの重要性を感じた。ただし、今回取得したログからは実際に共有環境へ切り替わったかどうかまでは確認できていない。

また、AIの回答には東京の特別区を13区とする誤りが含まれていた。システムが正常に動作することと、AIの回答が正確であることは別の問題であり、サービスの品質を確保するには両方を検証する必要があると考えた。

### 実装 の記録

- 変更したところと理由：
- plan の差分：
- 変更の前後の結果：
- 戻し方と、戻した結果：

### 発展1 の記録

- 接続先と、使ったモデル：
- API の仕様：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果：
- 元に戻した結果：

### 発展2 の記録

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

- 片付けの状況：済
- `terraform destroy` の最後の行：
- state 用のバケットの削除：
  Versions: 10 件を削除しました。
  DeleteMarkers: 5 件を削除しました。
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。