# profile-app-practice

## 概要

COACHTECH 教材 Tutorial 9-1-8「Laravel基礎ハンズオン」で作成した成果物です。
ルーティング・コントローラー・ビューの連携を使って、自己紹介ページを作成しました。

## 使用技術

- PHP 8.x
- Laravel 10.x
- Laravel Sail（Docker Compose）
- Blade テンプレート

## 学んだこと

- ルーティング（web.php）にURLを定義することで、アクセス先のURLを自分で決められることを学んだ
- コントローラーで準備したデータをビュー（Bladeファイル）に渡して画面に表示できることを学んだ
- ルーティング→コントローラー→ビューという、Laravelの基本的なリクエストの流れを理解した

## 動作確認

- sail up -d でSailを起動後、ブラウザで http://localhost/profile にアクセスし、プロフィールページが表示されることを確認しました
