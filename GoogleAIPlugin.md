Google AIを利用して、文字認識の補正を行います。  
(Vertex AIではなくGoogle AIに対応しています。Vertex AIはOpenAI互換のAPIが存在するので、[LLMPlugin](./LLMPlugin)を利用してください)

## 設定

![image](https://github.com/user-attachments/assets/a2f06b4e-73e7-4607-9aa3-6ff2277b3f1e)  
設定ダイアログのGoogleAIOptionsタブにパラメータを設定します。

パラメータの設定を行うと自動的に文字認識の補正が動作します。  
翻訳は「翻訳モジュール選択」から「LLM」を選択する必要があります。

|パラメータ名|説明|
|:-:|:-|
|IsEnabledCorrect|補正処理を利用する場合はチェックします|
|Model|モデルを選択します|
|ApiKey|APIキーを指定します|
|CorrectSample|認識補正の例を指定します。<br>`\|Plau\|Play\|`のように記述をすることで補正の精度が向上します|

## APIキーの取得

[Google AI StudioのAPIキーページ](https://aistudio.google.com/app/apikey)からAPIキーを作成します。  
(手元では無料プランのAPIキーにて動作確認を行っています)

