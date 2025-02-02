Google Apps Sctiptのスクリプトで利用可能な翻訳機能を用いて翻訳を行います。

## 設定
設定ダイアログのGoogle Apps Sctiptタブにパラメータを設定します。

![image](https://github.com/user-attachments/assets/9060bb7e-111e-458c-a86c-546c0beb294f)


> [!WARNING]
> 現在、ユーザーごとにスクリプトのデプロイが必須です。  
> 将来的には不要になる見込みです。

|パラメータ名|説明|
|:-:|:-|
|スクリプトのデプロイID|翻訳に利用するスクリプトのデプロイIDを指定します|

## スクリプトのデプロイ

[Google Apps Sctipt](https://script.google.com/)で「新しいプロジェクト」からプロジェクトを作成します。  
(プロジェクトの名前は自由に設定可能です)

![プロジェクトの作成](https://github.com/user-attachments/assets/82798138-13f1-4a96-a7c0-84ae8040b881)

[スクリプト](https://github.com/Freeesia/WindowTranslator/blob/master/Plugins/WindowTranslator.Plugin.GoogleAppsSctiptPlugin/service/translate.js)をコードに記載します。  
![コード](https://github.com/user-attachments/assets/3f36dd40-408d-493b-bf38-8078deef73a5)

「デプロイ」ボタンの「新しいデプロイ」からデプロイすることでスクリプトが利用できるようになります
![デプロイ](https://github.com/user-attachments/assets/25384977-e597-407d-9872-0324e1e440da)

「種類の選択」で「ウェブアプリ」を選択し、画像のようにオプションを設定します。  
(「説明」には自由に説明を入力可能です)  
「デプロイ」を選択することでスクリプトが利用可能になります。
![新しいデプロイ](https://github.com/user-attachments/assets/6bb4225b-459c-4b31-a19f-1408726f668e)

画面に表示された「デプロイID」をコピーし、WindowTranslatorの設定に入力してください。

> [!WARNING]
> この設定ではデプロイIDを知っている人は誰でもスクリプトを実行することが可能です。  
> セキュリティリスクにつながる恐れがあるので、不用意に公開しないでください。

![デプロイID](https://github.com/user-attachments/assets/25381284-f742-4fab-b472-6b78355ac0ee)

