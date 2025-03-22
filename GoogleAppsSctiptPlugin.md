Google Apps Sctiptのスクリプトで利用可能な翻訳機能を用いて翻訳を行います。

## Googleログインを利用する方法

1. `WindowTranslator.exe`を起動し、翻訳ボタンを押下します。  
   ![translate](https://github.com/user-attachments/assets/984ff3cb-985f-4c93-81b6-dadc91e25f2b)
2. 翻訳したいアプリのウィンドウを選択し、「OK」ボタンを押下します。  
   ![select](https://github.com/user-attachments/assets/b4069462-fc3c-4436-a473-8a3400db20da)
3. 「全体設定」タブの「言語設定」から翻訳元・翻訳先を選択します。  
   ![language](https://github.com/user-attachments/assets/ec9ab9c0-eac8-4017-85f3-f7d3ee079396)
4. 設定完了後、「OK」ボタンを押下して設定画面を閉じます。  
   > OCR機能のインストールが必要な場合があります。  
   > 指示に従いインストールしてください。
5. ブラウザが起動し、Googleのログイン画面が表示されます。  
   ![login](https://github.com/user-attachments/assets/81d9c1c9-cb28-48fb-9192-3614dcaa96be)
6. ログイン後、アクセス許可を求められるので「すべて選択」し「続行」ボタンを押下します。
   ![auth](https://github.com/user-attachments/assets/4f4bd47b-e616-4435-8b49-d87d574bdc72)
7. しばらくすると翻訳結果がオーバーレイで表示されます。  
   ![result](https://github.com/user-attachments/assets/b34421e5-4be4-4da5-be32-d321aa28e781)

## 独自スクリプトを利用する方法

### 設定
設定ダイアログのGoogle Apps Sctiptタブにパラメータを設定します。

![image](https://github.com/user-attachments/assets/9060bb7e-111e-458c-a86c-546c0beb294f)

|パラメータ名|説明|
|:-:|:-|
|スクリプトのデプロイID|翻訳に利用するスクリプトのデプロイIDを指定します。 </br> (IDを指定しない場合は、Googleログインで利用できるデフォルトのスクリプトが利用されます)|

### スクリプトのデプロイ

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

