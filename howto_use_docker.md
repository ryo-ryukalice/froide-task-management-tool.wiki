# dockerでrailsを動かす

## dockerの環境を作る
- mac  
https://docs.docker.com/docker-for-mac/

- windows  
https://docs.docker.com/docker-for-windows/  

上記のどちらかをインストールする。

## 初回起動
アプリのルートディレクトリにて作業する。 
 
`database.yml` をコピーする。
```
$ cp config/database.yml.example config/database.yml
```
コピーした `database.yml` の `default` の項目に下記を追記する。
```
username: <%= ENV['FROIDE-TASK-MANAGEMENT-TOOL_DATABASE_USERNAME'] %>
password: <%= ENV['FROIDE-TASK-MANAGEMENT-TOOL_DATABASE_PASSWORD'] %>
host: <%= ENV['FROIDE-TASK-MANAGEMENT-TOOL_DATABASE_HOST'] %>
```
`-d` オプションを入れて起動。（ビルドが始まるので気長に待つ）
```
$ docker-compose up -d
```
DBを作る。
```
$ docker-compose run rails bundle exec rake db:create
$ docker-compose run rails bundle exec rake db:migrate
$ docker-compose run rails bundle exec rake db:seed
```
一度dockerを停止後、再度起動する。
```
$ docker-compose stop
$ docker-compose up
```

## 二回目以降
```
$ docker-compose up
```
※ `docker-compose up` コマンドでコンテナを起動すると、  
自動的に `bundle install` される設定になっています。

## Tips
- コンテナの停止  
`docker-compose stop` または `Ctrl + C` で停止できる。

- `-d` オプション  
デーモンでdockerが起動される。  
いつものrailsのログをターミナルから眺めたい場合は `-d` を外して起動する。

- rails consoleの起動  
`docker-compose run rails bundle exec rails console`

- コンテナの中に入っていろいろする  
`docker-compose run "入りたいコンテナ" "入る時に流すコマンド"`  
ex.) `docker-compose run rails bin/bash` 