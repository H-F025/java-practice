### Java 課題共通雛形リポジトリ

1. このリポジトリを研修用のフォルダにクローンする

```
git clone https://github.com/YuYoshida7211/java-basic.git
```

2. mvn のインストール
3. java のインストール
4. docker コンテナを立ち上げる

```
// dockerビルド
docker compose build

// dockerをバックグラウンドで起動
docker compose up -d

```

### docker コンテナに入る

```
docker exec -it postgres-container bash

```

### コードの修正後以下コマンドでコンテナを立ち上げ直して、レスポンスを確認する

```

docker compose restart app

```

### PostgreSQL に入る

```

docker exec -it postgres-container psql -U postgres -d demo

```

データベース選択

```

\c db名

```

テーブル作成

```

create table users(id int,name varchar(10));

```

データ挿入

```

insert into users values (1, 'Yamada');

```

dump する方法

```

docker exec -i postgres-container pg_dump -U postgres demo > dump.sql

```
