# 開発環境構築（Docker）

## 前提
- WSL2 + Docker Desktop（WSL連携を有効化）、または WSL 内に Docker Engine
- リポジトリは WSL 内（例: `~/development`）に clone すること（`/mnt/c/...` は遅いので避ける）

## 初回手順
```bash
git clone <このリポジトリのURL>
cd SoftwareEngineering
cp .env.example .env
docker compose up --build
```

起動後:
- アプリ: http://localhost:8000
- 開発用メール受信箱: http://localhost:8025

## よく使うコマンド
```bash
docker compose up -d                                   # バックグラウンド起動
docker compose down                                    # 停止（DBデータは残る）
docker compose down -v                                 # 停止 + DBデータ削除（初期化）
docker compose logs -f web                             # ログ確認
docker compose exec web python manage.py <コマンド>    # manage.py 実行
docker compose exec web python manage.py startapp <名前>   # Django app 追加
docker compose exec web python manage.py makemigrations
docker compose exec db mysql -uapp -papp app           # MySQL に接続
```

## トラブルシュート
- ファイルが root 所有になる → `.env` に `UID=$(id -u)` `GID=$(id -g)` を追記し `docker compose up --build`
- ポート 8000 が使用中 → `docker-compose.yml` の `"8000:8000"` を `"8001:8000"` 等に変更
