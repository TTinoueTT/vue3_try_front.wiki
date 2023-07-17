## Sequelで接続できない時に

sequelに接続しようとした時に以下のエラーが発生した。
```
Unable to connect to host 127.0.0.1, or the request timed out.

Be sure that the address is correct and that you have the necessary privileges, or try increasing the connection timeout (currently 10 seconds).

MySQL said: Authentication plugin 'caching_sha2_password' cannot be loaded: dlopen(/usr/local/mysql/lib/plugin/caching_sha2_password.so, 0x0002): tried: '/usr/local/mysql/lib/plugin/caching_sha2_password.so' (no such file), '/System/Volumes/Preboot/Cryptexes/OS/usr/local/mysql/lib/plugin/caching_sha2_password.so' (no such file), '/usr/local/mysql/lib/plugin/caching_sha2_password.so' (no such file)
```
mysqlクライアントのプラグイン認証について説明されているようだが、
[こちら](https://anamorphosis.net/tech/sequelpro%E3%81%ABconnect%E3%81%A7%E3%81%8D%E3%81%AA%E3%81%84%E6%99%82%E3%81%AE%E5%AF%BE%E5%87%A6%E6%B3%95/)が参考記事となった

ルート権限でDBに接続

```bash
docker exec -it vue3_try-db-1 mysql -u root -p
# パスワードを入力してmysqlにログイン

mysql> show databases; # DB一覧を確認
mysql> select user, host from mysql.user; # ユーザ一覧を確認
mysql> show grants for ユーザ名; # 権限変更を確認
mysql> ALTER USER 'ユーザ名'@'%' IDENTIFIED WITH mysql_native_password BY 'パスワード'; # ユーザの認証プラグインを mysql_native_password に変更
mysql> FLUSH PRIVILEGES; # 権限変更の反映を実行
```

dockerで起動したコンテナへの接続には
```txt
Name: vue3_try-db-1
Host: 127.0.0.1
Username: 環境変数で定義しているユーザ名
Password: 環境変数で定義しているパスワード
Database: 入力しない
Port: 環境変数で定義しているポート番号
```


ログインに行うユーザの認証プラグインを変更することで、Sequelの接続が行えるようになる。