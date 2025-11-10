これは、 https://github.com/yyoshidaweb/leave-request-workflow/issues/5 実施時のメモです

PostgreSQLをローカルPCにインストールし、以下のコマンドでデータベースを作成

```
createdb leave-request-workflow
```

以下のファイルを作成し、必要なコードを記述する。
* `Dockerfile`
* `src/main/resources/application-prod.properties`

以下のコマンドを実行
1. dockerイメージをビルド（コードを変更する度に実行する必要があります）
```
docker build -t leave-request-workflow .
```

2. dockerでアプリを起動
```
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e DATABASE_URL=jdbc:postgresql://host.docker.internal:5432/leave_request_workflow \
  -e DATABASE_USER=$(whoami) \
  -e DATABASE_PASSWORD= \
  leave-request-workflow
```

http://localhost:8080 にアクセスし、アプリが動作すれば成功