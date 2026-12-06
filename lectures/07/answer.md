# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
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
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-230cc7abc7115741af99764fe9"
- STEP 4 の `cloudfront_distribution_id`："E89NG3OLXW50U"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-06T03:02:10.441000+00:00 2026/12/06/[$LATEST]f9854275e25848059617c2583d064368 Calling Bedrock invoke_model API with payload: {"messages": [{"role": "user", "content": [{"text": "生成AIについて説明をしてください。"}]}], "inferenceConfig": {"maxTokens": 512, "stopSequences": [], "temperature": 0.7, "topP": 0.9}}
2026-12-06T03:02:13.101000+00:00 2026/12/06/[$LATEST]f9854275e25848059617c2583d064368 Bedrock response: {"output": {"message": {"content": [{"text": "生成AI（Generative AI）とは、与えられたデータから新しいデータを生成する人工知能の一種です。以下に、その主要な概念と応用例を説明します。\n\n### 主要な概念\n\n1. **データ生成**:\n   生成AIは、学習したデータから新しいデータを生成します。このプロセスは、確率モデルやニューラルネットワークを使用して行われます。\n\n2. **学習方法**:\n   生成AIは通常、大規模なデータセットを使って学習されます。学習方法としては以下のようなものがあります：\n   - **生成対立ネットワーク（GAN）**: 生成ネットワークと判別ネットワークが対立的に学習し、生成ネットワークは偽データを作り出し、判別ネットワークは偽データと本物のデータを区別します。\n   - **変分オートエンコーダ（VAE）**: 潜在空間を学習し、その空間から新しいデータを生成します。\n   - **言語モデル**: 自然言語処理で使われ、テキストデータを生成します（例：OpenAIのGPTシリーズ）。\n\n### 応用例\n\n1. **画像生成**:\n   GANやVAEを使用して、リアルな写真やアート作品を生成します。例えば、DeepArtやStyleGANは有名な画像生成モデルです。\n\n2. **テキスト生成**:\n   自然言語処理の分野で、テキスト生成に広く利用されています。例えば、Chatbotや自動記事生成ツールがこれに該当します。\n\n3. **音楽生成**:\n   音楽データから新しいメロディーや楽曲を生成します。例えば、DeepMindのMagentaプロジェクトは、音楽生成にAIを用いていることで知られています。\n\n4. **ゲーム内のコンテンツ生成**:\n   ゲーム内のオブジェクトやマップを生成し、ゲームのダイナミズムを高めます。\n\n5. **デザインとアート**:\n   生成AIはデザインやアートにも応用され、ユニークなデザインやアートワークを自動生成します。\n\n### 利点と課題\n\n**利点**:\n- 新しいコンテンツを自動で生成できるため、創造性の拡大に役立ちます。\n- データの利用効率"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 9, "outputTokens": 512, "totalTokens": 521, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

## 宿題
- どこまで進んだか：基礎

### 構成の概要
  - 実行環境： "python3.14"
  - 環境変数（MODEL_ID、SHARED_BEDROCK_ROLE_ARN）：
  - "us.amazon.nova-lite-v1:0"
  - "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"

### 動作
- 公開URLをブラウザで開けた：はい
- 短い質問を送信した：はい
- 回答が返った：はい
- ログを確認した：はい
- ログ確認の結果：演習欄に残しました

### 公開範囲・認証
- 公開範囲：公開URLはアクセス可能だが、アプリの利用にはログインが必要
- 認証方式：メールアドレスとパスワードによるログイン
- 確認結果：
  - ログイン前：アプリの機能を利用きませんでした
  - ログイン後：アプリを利用できました

### 月額試算

#### 1. 想定利用条件

1日平均500質問、月30日稼働することを想定する。

| 項目 | 想定値 |
|---|---:|
| 1日あたりの質問数 | 500質問 |
| 月間稼働日数 | 30日 |
| 月間質問数 | 15,000質問 |
| Lambda実行回数／質問 | 1回 |
| Bedrock呼び出し回数／質問 | 1回 |

月間質問数の計算：

500質問 × 30日  
＝ 15,000質問／月

#### 2. 実行環境

Terraformのstate情報およびCloudWatchの実行ログから、以下の設定値を確認した。

| 項目 | 設定値 |
|---|---|
| LLMサービス | Amazon Bedrock |
| 利用モデル | Amazon Nova Lite |
| モデルID | `us.amazon.nova-lite-v1:0` |
| 推論方式 | Geo Cross-region inference |
| 料金体系 | Standard Tier |
| 呼び出し元リージョン | us-east-1（米国東部・バージニア北部） |
| Lambdaリージョン | us-east-1 |
| Lambda CPUアーキテクチャ | x86_64 |
| Lambdaメモリ割当量 | 128 MB（0.125 GB） |
| 最大出力トークン数 | 512 tokens |

#### 3. CloudWatchによる実測結果

チャットアプリから質問を送信し、CloudWatchのログからトークン使用量およびLambdaの実行時間を2回測定した。

| 測定項目 | 1回目 | 2回目 | 平均値 |
|---|---:|---:|---:|
| 入力トークン数 | 9 | 9 | 9 |
| 出力トークン数 | 512 | 512 | 512 |
| 合計トークン数 | 521 | 521 | 521 |
| 実行時間（ms） | 4,551.07 | 4,373.11 | 4,462.09 |
| 課金対象実行時間（ms） | 4,916 | 4,701 | 4,808.5 |
| メモリ割当量（MB） | 128 | 128 | 128 |
| 最大メモリ使用量（MB） | 90 | 90 | 90 |
| 初期化時間（ms） | 364.15 | 327.28 | 345.715 |

料金試算には、2回の実測結果の平均値を使用

#### 4. Amazon Bedrockの料金試算

| 項目 | 値 |
|---|---:|
| 入力トークン数／質問 | 9 tokens |
| 出力トークン数／質問 | 512 tokens |
| 合計トークン数／質問 | 521 tokens |
| 月間質問数 | 15,000質問 |
| 入力単価／100万tokens | $0.06 |
| 出力単価／100万tokens | $0.24 |

- 月間トークン使用量

入力トークン数：

9 × 15,000  
＝ 135,000 tokens  
＝ 0.135M tokens／月

出力トークン数：

512 × 15,000  
＝ 7,680,000 tokens  
＝ 7.68M tokens／月

合計トークン数：

135,000 ＋ 7,680,000  
＝ 7,815,000 tokens  
＝ 7.815M tokens／月

- 月額料金の計算

入力料金：

0.135 × $0.06  
＝ $0.0081／月

出力料金：

7.68 × $0.24  
＝ $1.8432／月

LLM API合計：

$0.0081 ＋ $1.8432  
＝ $1.8513／月

- Bedrock料金試算結果

| 課金項目 | 月間使用量 | 単価 | 月額料金 |
|---|---:|---:|---:|
| 入力トークン | 0.135M | $0.06／100万tokens | $0.0081 |
| 出力トークン | 7.68M | $0.24／100万tokens | $1.8432 |
| 合計 | 7.815M | ― | **$1.8513** |

#### 5. AWS Lambdaの料金試算

| 項目 | 値 |
|---|---:|
| リージョン | us-east-1 |
| CPUアーキテクチャ | x86_64 |
| メモリ割当量 | 128 MB |
| メモリ割当量（GB換算） | 0.125 GB |
| 平均課金対象実行時間 | 4.8085秒 |
| 月間リクエスト数 | 15,000回 |
| リクエスト単価 | $0.20／100万回 |
| 実行時間単価 | $0.0000166667／GB秒 |
| リクエスト無料利用枠 | 1,000,000回／月 |
| 実行時間無料利用枠 | 400,000 GB秒／月 |

- 月間実行時間の計算

メモリ容量の換算：

128 MB ÷ 1,024  
＝ 0.125 GB

平均課金対象実行時間：

(4,916 ＋ 4,701) ÷ 2  
＝ 4,808.5 ms  
＝ 4.8085秒

1リクエストあたりの実行量：

0.125 GB × 4.8085秒  
＝ 0.6010625 GB秒

月間実行量：

0.6010625 GB秒 × 15,000回  
＝ 9,015.9375 GB秒／月

- パターン1：無料利用枠を考慮しない場合

- リクエスト料金

15,000 ÷ 1,000,000 × $0.20  
＝ $0.003／月

- 実行時間料金

9,015.9375 × $0.0000166667  
≒ $0.150266／月

- Lambda合計料金

$0.003 ＋ $0.150266  
≒ $0.153266／月

| 課金項目 | 月間使用量 | 単価 | 月額料金 |
|---|---:|---:|---:|
| リクエスト料金 | 15,000回 | $0.20／100万回 | $0.003 |
| 実行時間料金 | 9,015.9375 GB秒 | $0.0000166667／GB秒 | $0.150266 |
| 合計 | ― | ― | **$0.153266** |

- パターン2：無料利用枠を適用する場合

| 課金項目 | 月間無料利用枠 | 想定利用量 | 無料枠消費率 |
|---|---:|---:|---:|
| リクエスト数 | 1,000,000回 | 15,000回 | 1.50% |
| 実行時間 | 400,000 GB秒 | 9,015.9375 GB秒 | 2.25% |

-  リクエスト料金

15,000回 ＜ 1,000,000回

無料利用枠内に収まるため、$0／月となる。

-  実行時間料金

9,015.9375 GB秒 ＜ 400,000 GB秒

無料利用枠内に収まるため、$0／月となる。

- Lambda合計料金

$0 ＋ $0  
＝ $0／月

| 課金項目 | 無料枠適用前 | 無料枠適用後 |
|---|---:|---:|
| リクエスト料金 | $0.003 | $0 |
| 実行時間料金 | $0.150266 | $0 |
| 合計 | $0.153266 | **$0** |


#### 6. 月額利用料金の総合試算

| サービス・課金項目 | 無料枠適用前（月額） | 無料枠適用後（月額） |
|---|---:|---:|
| Bedrock：入力トークン | $0.0081 | $0.0081 |
| Bedrock：出力トークン | $1.8432 | $1.8432 |
| Bedrock小計 | $1.8513 | $1.8513 |
| Lambda：リクエスト料金 | $0.003 | $0 |
| Lambda：実行時間料金 | $0.150266 | $0 |
| Lambda小計 | $0.153266 | $0 |
| 月額合計 | **$2.004566** | **$1.8513** |
| 月額合計（概算） | **$2.00** | **$1.85** |

### AI ツールを使った箇所と、自分で確かめた範囲：
  - 確認にAIツールは使いませんでした。
  - logファイルを出力して自分で確認する形にしました。

### 気づき・疑問：
  - awsの画面上で設定するよりterraformを使って一括管理することで、運用・管理が柔軟に行えることは理解できましたが、一つ一つの設定を指さし確認できるほど理解が追い付いていないので気づきや疑問がまだ出てきておりません。

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
