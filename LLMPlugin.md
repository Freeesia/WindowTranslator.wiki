生成AIを利用して、文字認識の補正や翻訳を行います。  
OpenAIと互換のあるREST APIを提供するサービスを利用できます。

> プロンプトを日本語で指定しているため、日本語の指示追従能力があるLLMでないと動作しない可能性があります。

## 設定

![image](https://github.com/user-attachments/assets/9ad9bd3c-421a-447a-acc2-84fae32004d5)  
設定ダイアログのLLMOptionsタブにパラメータを設定します。

パラメータの設定を行うと自動的に文字認識の補正が動作します。  
翻訳は「翻訳モジュール選択」から「LLM」を選択する必要があります。

|パラメータ名|説明|
|:-:|:-|
|IsEnabledCorrect|補正処理を利用する場合はチェックします|
|Model|利用するLLMサービスのモデル名を指定します|
|ApiKey|利用するLLMサービスのAPIキーを指定します|
|EndPoiont|OpenAI以外のサービスを利用する場合はサービスのURLを指定します|
|CorrectSample|認識補正の例を指定します。<br>`\|Plau\|Play\|`のような記述をすることで補正の精度が向上します|
|TranslateSample|翻訳の例を指定します。<br>`\|Text Blip Sounds\|文字送り効果音\|`のような記述をすることで補正の精度が向上します|
