# WSL2 + Laravel + Docker <!-- omit in toc -->

## 目次 <!-- omit in toc -->

- [前提](#前提)
- [1. Laravelプロジェクトの作成](#1-laravelプロジェクトの作成)
- [2. docker-compose.yml を作成](#2-docker-composeyml-を作成)
- [3. PHP-FPM 用 Dockerfile を作成](#3-php-fpm-用-dockerfile-を作成)
- [4. Nginx 設定ファイルを作成](#4-nginx-設定ファイルを作成)
- [5. コンテナをビルド\&起動](#5-コンテナをビルド起動)
- [6. Laravel の .env を修正(WSL側で編集)](#6-laravel-の-env-を修正wsl側で編集)
- [7. マイグレーションの実行](#7-マイグレーションの実行)
- [8. 所有者とパーミッション変更(WSL側で実行)](#8-所有者とパーミッション変更wsl側で実行)
- [9. ブラウザからアクセス](#9-ブラウザからアクセス)

## 前提

- WSL
  - PHP, composer,Laravel Installer, Docker Engineはインストール済み

- コンテナ
  - app(Laravelアプリケーション)
  - web(NGINX)
  - db(MySQL)

- バージョン
  - PHP 8.3
  - Laravel 12
  - NGINX 1.28.1
  - MySQL 8.0

- アプリケーションについては実行のみコンテナで行い、プロジェクトを作成、編集はWSLで行う
- NGINXとMySQLについて公式のイメージを使用

ディレクトリ構成

```sh
laravel-docker-sample/
├── docker
│   ├── nginx
│   │   └── default.conf
│   └── php
│       └── Dockerfile
├── docker-compose.yml
├── laravel-app
```

## 1. Laravelプロジェクトの作成

```sh
# プロジェクト用ディレクトリを作成
mkdir -p ~/laravel-docker-sample
cd laravel-docker-sample

#Laravelプロジェクト作成
laravel new laravel-app
```

プロジェクト作成時の質問

Which starter kit would you like to install?  
NONE

Which testing framework do you prefer?  
Pest

Do you want to install Laravel Boost to improve AI assisted coding?  
No

Which database will your application use?  
MySQL

Default database updated. Would you like to run the default database migrations?  
Yes

Would you like to run npm install and npm run build?  
Yes

## 2. docker-compose.yml を作成


docker-compose.yml：

```yml
services:
  app:
    build:
      context: ./docker/php
    container_name: laravel-app
    working_dir: /var/www/html
    volumes:
      - ./laravel-app:/var/www/html
    depends_on:
      - db

  web:
    image: nginx:stable
    container_name: laravel-nginx
    ports:
      - "8080:80"
    volumes:
      - ./laravel-app:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app

  db:
    image: mysql:8.0
    container_name: laravel-mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: laravel
      MYSQL_USER: laravel
      MYSQL_PASSWORD: laravel
    ports:
    # WSL側のMySQLと競合しないようにポートを変更
      - "3307:3306"
    volumes:
      - db-data:/var/lib/mysql

volumes:
  db-data:
```
## 3. PHP-FPM 用 Dockerfile を作成

```sh
mkdir -p docker/php
```

docker/php/Dockerfile：

```Dockerfile
FROM php:8.3-fpm

RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libzip-dev \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    && docker-php-ext-install pdo_mysql zip

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
```

## 4. Nginx 設定ファイルを作成

```sh
mkdir -p docker/nginx
```

docker/nginx/default.conf：

```conf
server {
    listen 80;
    server_name localhost;

    root /var/www/html/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass app:9000;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

## 5. コンテナをビルド&起動

```sh
docker compose build
docker compose up -d
```

## 6. Laravel の .env を修正(WSL側で編集)

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=laravel
```

## 7. マイグレーションの実行

```sh
docker compose exec app php artisan migrate
```

## 8. 所有者とパーミッション変更(WSL側で実行)

PHP-FPM は www-data ユーザーで動くが、WSL 側のディレクトリ(strage, bootstrap/cache/)に
書き込めないとPermission denied になる。

laravel-app：

```sh
sudo chown -R $USER:www-data storage bootstrap/cache
sudo chmod -R 775 storage bootstrap/cache
```

## 9. ブラウザからアクセス

ブラウザから localhost:8080 にアクセスして、Laravelのデフォルトページが表示されることを確認
