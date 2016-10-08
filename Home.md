Welcome to the wish-infra wiki!

# 2016-10-8

1. 公式の設定を取得する
2. うまくいかない
3. 初期化
4. ISPに接続する設定のみ行う
5. 固定IPの設定のみおこなう
   - 固定IPアドレス用のユーザIDとパスワードをISPとして設定し、次の設定を行う[so-net](https://www.so-net.ne.jp/staticip/settei/index.html)
    ``` 
pp select 1
ip pp address 121.101.74.63
    ```
6. 


# 2016-9-10

1. ルーターに設定を行った
2. 設定がよくわからないことになったので、リセット
3. 公式から設定をダウンロードした[rtx1210 DMZ](http://jp.yamaha.com/products/network/solution/internet/server/)
4. ルーターに公式の設定を送るのにUSBが必要だったが、ない
5. 次回に持ち越し

# ルーターログイン（初期パスワード）
- anonymous
- パスなし

# ルーター初期化
1. 電源を切る
2. microSD、USB、DOWNLOADの３つのボタンを押したまま電源を入れる
3. しばらく待つと初期化されて起動される

初期IPアドレス：192.168.100.1

# so-net固定IP設定
https://www.so-net.ne.jp/staticip/settei/index.html