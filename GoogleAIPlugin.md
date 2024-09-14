Google AIを利用して、翻訳・文字認識の補正を行います。  
(Vertex AIではなくGoogle AIに対応しています。Vertex AIはOpenAI互換のAPIが存在するので、[LLMPlugin](./LLMPlugin)を利用してください)

## 設定

![image](https://github.com/user-attachments/assets/218bf67b-3061-4313-bf58-b0a67b6897fb)


設定ダイアログのGoogleAIOptionsタブにパラメータを設定します。

* 認識補正を行う場合は、「認識補正を利用するか」にチェックを入れます
* 翻訳を行う場合は、全体設定タブの「翻訳モジュール選択」から「GoogleAI」を選択します

|パラメータ名|説明|
|:-:|:-|
|認識補正を利用するか|補正処理を利用する場合はチェックします|
|使用するモデル|モデルを選択します。`Gemini15Flash`の方が安価です|
|ApiKey|APIキーを指定します|
|補正サンプル|認識補正の例を指定します。<br>`\|Plau\|Play\|`のように記述をすることで補正の精度が向上します|
|翻訳時に利用する文脈情報|翻訳時に対象アプリについての詳細を記載することで、そのアプリの雰囲気に合った翻訳を行います|

## APIキーの取得

[Google AI StudioのAPIキーページ](https://aistudio.google.com/app/apikey)からAPIキーを作成します。  

> 手元では有料プランのAPIキーにて動作確認を行っています  
> 無料プランの場合、1分当たりの処理回数制限に到達する可能性があります
