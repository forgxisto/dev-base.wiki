## 使用イメージ

* node
* https-portal （開発環境用）

## 技術スタック

* AWS S3, CloudFront
* React

## 設定ファイル

### Envfiles/node.env

```
PORT=8000 # dev-server
AWS_ACCESS_KEY_ID=xxxxxxxxxxxxxxx
AWS_SECRET_ACCESS_KEY=xxxxxxxxxxxxxxx
AWS_DEFAULT_REGION=ap-northeast-1
AWS_REGION=ap-northeast-1
AWS_SESSION_TOKEN=xxxxxxxxxxxxxxx
```

### docker-compose.yml

```
# http://docs.docker.jp/compose/rails.html
# https://hub.docker.com/_/mysql/
version: '3.7'
services:

  node:
    build:
      context: .
      dockerfile: ./Dockerfiles/node.Dockerfile
    container_name: node
    # command: bash -c 'yarn start --host 0.0.0.0' # <= 毎回起動がめんどいときはアンコメント
    ports:
      - '8000:8000'
    env_file:
      - ./Envfiles/node.env
    volumes:
      - ./node:/app:cached
    tty: true

  https-portal:
    image: steveltn/https-portal:1
    container_name: https-portal
    restart: always
    ports:
      - '80:80'
      - '443:443'
    links:
      - node
    depends_on:
      - node
    environment:
      WEBSOCKET: 'true'
      DOMAINS: 'loopback.forgxisto.com -> http://node:8000/'
      STAGE: local
      FORCE_RENEW: 'true'
    volumes:
      - ./https-portal:/var/lib/https-portal:cached
```

## 初期設定

```
# 1. ReactAPPを作る
docker-compose run node npx create-react-app . --typescript

# 2. 起動
docker-compose up -d
## https-portalの初回起動時に`https-portal/dhparam.pem`が作成されますが、完了まで（内容が書き終わるまで）そこそこ時間がかかります。
## コーヒーでも淹れながら気長に待ちましょう。

# 3. コンテナに入ってAmplifyでデプロイ設定
docker-compose exec node bash
amplify init
amplify add hosting
```


## デプロイ

```
docker-compose run node amplify publish
```
