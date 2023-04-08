# プロジェクト管理

<details>

- タスク管理

[JIRA](https://banarsbaseball.atlassian.net/jira/software/c/projects/BHPS/boards/2)で管理する

- ドキュメント管理

</details>

# 開発環境構築

<details>

- Docker Desktop for windowsをインストール
- vscodeをインストール
> 拡張機能のDev Containersをインストールする

![image](https://user-images.githubusercontent.com/115715953/221399927-6f096a60-f731-4101-9f30-d28132e23864.png)

**※Dev Containersのversionはプレリリースバージョンを使用する**

**※現状のデフォルトバージョンだとリモートコンテナの起動が上手くいかない**

参考記事：https://qiita.com/chovin/items/4c32bf1a9d50ecd2853f

- docker desktopが起動していることを確認（左下のdockerマークが緑であればOK）

![image](https://user-images.githubusercontent.com/115715953/221400370-97a7f675-66c0-4471-b467-987034439f99.png)

- vscodeのターミナルでdockerコマンドが使用できるか確認

![image](https://user-images.githubusercontent.com/115715953/221400193-ef414fc5-8f3b-4125-8edd-2bbb4c280256.png)

- docker下で以下コマンドを実行してdockerのイメージを生成、コンテナを起動する

`docker compose up -d`

- 以下コマンドでdockerコンテナが起動していることを確認（立ち上がっていない場合はdocker desktopでログみたりすると失敗した原因がわかるかも）

`docker ps`

![image](https://user-images.githubusercontent.com/115715953/221400303-9bc51445-4c6d-4960-856f-3944b8a0d971.png)

- phpMyadmin, MySQLが使用できることの確認

`http://localhost:4200/`にアクセスする

下記画像のようにphpMyadminが開ければOK
![image](https://user-images.githubusercontent.com/115715953/221400463-fba76428-0e0b-4346-8239-c2a36db110b3.png)

- 開かない場合は3分くらい待ってからリトライすると開くかも（dockerが起動してから開けるようになるまで少し時間がかかるっぽい）

</details>

# アプリ起動方法

<details>

Dev Containerに入る

- 左下の緑のボタンを押下する

![image](https://user-images.githubusercontent.com/115715953/221400710-70ec0e12-b809-4db4-9add-667985b91af2.png)

- アクションメニューのプルダウンが表示されるので、`Reopen In Container`を選択してコンテナに入る

![image](https://user-images.githubusercontent.com/115715953/221400758-cf3ee1f0-cb84-4fe3-b02c-1b958130d2f5.png)

- 入ると、左下の緑に`Dev Container`と表示され、デフォルトでappディレクトリ下に入るようになっている（pwdで確認してみると良い）

![image](https://user-images.githubusercontent.com/115715953/221400839-33f843cd-eb67-4e01-b462-ed48ed2f099d.png)
![image](https://user-images.githubusercontent.com/115715953/221400848-bd0f0ae6-26eb-4c6e-ac99-b9668d608d94.png)


- build.gradleファイルが存在するフォルダに移動し、以下のコマンドでビルド

`sh gradlew build`

![image](https://user-images.githubusercontent.com/115715953/221399518-7d1b657c-37a8-437d-8fc8-1c74254a73de.png)

- ビルドが通ったら、以下のコマンドで起動

`java -jar build/libs/sample-0.0.1-SNAPSHOT.jar`

![image](https://user-images.githubusercontent.com/115715953/221399501-d1c85314-2b58-4995-be89-5821411c4327.png)

- アプリが起動すると、ポート8080番が使用される

`http://localhost:8080/XXXX`

にアクセスできるようになる

例）UserControllerに@RequestMapping("user/getUser")を付与したメソッドを実装してあるので、

- `http://localhost:8080/user/getUser`をたたくと、メソッドが実行され、このメソッドはuserテーブルのレコードを全て返すように実装しているので、userテーブルの内容が全て表示される

![image](https://user-images.githubusercontent.com/115715953/221399777-f02a36a0-32ce-4248-ab54-d23946e81c29.png)

- アプリを起動した状態で、`http://localhost:8080/swagger-ui/index.html`にアクセスすると、SwaggerからAPI定義を確認できる

![image](https://user-images.githubusercontent.com/112244971/227753478-4e2df549-8534-42e9-8527-d73ac99b5f41.png)

- `Try it out`からAPIを実行できるので、テストはSwaggerを使って行う

![image](https://user-images.githubusercontent.com/112244971/227753486-49101af0-de63-4529-ba96-c6370c5193bf.png)

</details>