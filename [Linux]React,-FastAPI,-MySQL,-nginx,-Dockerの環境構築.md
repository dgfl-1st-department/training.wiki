# 開発環境構築ガイド(Linux環境)

このドキュメントでは、Linux環境においてReact (Vite) と FastAPI を組み合わせた開発環境を構築する手順を説明します。

## 前提条件

* **作業ディレクトリ**: `~/workdir/webapp` をベースとします。
* **OS**: Ubuntu 20.04 LTS
* **Node.js**: `nvm` 等でインストール済み（v20以上推奨）。未インストールの場合は以下を実行してください。
```powershell
# 1. nvmのインストール
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc

# 2. 再起動
一度Ubuntuの画面を閉じ、再度開く。

# 3. Node.jsのインストール
nvm install --lts
nvm use --lts
```

* **uv**: Python本体や仮想環境を高速で管理するツール。未インストールの場合は以下を実行してください。
```powershell
# uvのインストール
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env

```
---

## Frontend: React (Vite) のセットアップ

フロントエンドは高速なビルドツールである **Vite** を使用して構築します。

### 1. プロジェクトの作成

作業ディレクトリへ移動し、Reactプロジェクトを生成します。

```powershell
cd ~/workdir/webapp
npm create vite@latest frontend -- --template react
```
* `◇  Use Vite 8 beta (Experimental)?:` **No**を選択
* `◇  Install with npm and start now?:` **No**を選択

### 2. 依存ライブラリのインストール

作成したディレクトリに移動し、必要なパッケージをインストールします。

```powershell
cd frontend
npm install axios  # API通信用ライブラリ
npm install

```

### 3. 開発サーバーの起動

```powershell
npm run dev

```

* **確認**: ブラウザで [http://localhost:5173/](http://localhost:5173/) を開き、ViteとReactのロゴが表示されれば成功です。
* **停止**: `Ctrl + C`

---

## Backend: FastAPI のセットアップ

バックエンドは Python の高速フレームワーク **FastAPI** を使用します。  
パッケージ管理には **uv** を使用し、Python 本体のインストールから仮想環境の構築までを一括で行います。

### 1. プロジェクトの初期化

```powershell
cd ~/workdir/webapp
# backendディレクトリを作成して初期化
uv init backend --app
cd backend

```

### 2. FastAPIとサーバーの追加

`uv add` を使うと、ライブラリのインストールと同時に `pyproject.toml`（管理帳簿）が自動更新されます。

```powershell
uv add fastapi uvicorn

```

> **Note**: このコマンドを実行すると、自動的に `.venv` が作成され、適切なPythonバージョンがセットアップされます。

### 3. main.py の作成

`~/workdir/webapp/backend/main.py`を以下の内容にします。

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World with uv!"}

```

### 4. APIサーバーの起動

uv経由で実行することで、常に正しい仮想環境のPythonが使用されます。

```powershell
uv run uvicorn main:app --reload

```
* **確認**: ブラウザで [http://127.0.0.1:8000/](http://127.0.0.1:8000) を開き、`{"message":"Hello World with uv!"}` と表示されれば成功です。
* **APIドキュメント**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)で自動生成されたSwagger UIを確認できます。
* **停止**: `Ctrl + C`

---

## Database: MySQL のセットアップ

データの保存には **MySQL** を使用します。
### 1. MySQL のインストール

```bash
sudo apt update
sudo apt install mysql-server -y

```

### 2. サービスの起動と自動起動設定

```bash
sudo systemctl start mysql
sudo systemctl enable mysql

```

### 3. 初期設定（セキュリティ設定）

以下のコマンドを叩くと対話形式で設定が始まります。

```bash
sudo mysql_secure_installation

```

* **パスワード設定**: 強固なものを設定してください。
* **不要な設定の削除**: 基本的にすべて `Y` (Yes) でOKです。

> [!TIP]
> もし `sudo mysql` でパスワードなしでログインできてしまう場合は、以下の手順でパスワード認証を有効にします。
> #### 1. MySQLにログイン
> まずは現在の権限（sudo）を使ってログインします。
> ```bash
> sudo mysql
> ```
> #### 2. rootパスワードの設定と認証方式の変更
> 以下のSQLを実行します。`YOUR_PASSWORD` の部分は、`.env` ファイルに記載する予定のパスワードに置き換えてください。
> ```sql
> -- rootユーザーのパスワードを変更し、認証方式をパスワード(mysql_native_password)にする
> ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY 'YOUR_PASSWORD';
> 
> -- 設定を反映
> FLUSH PRIVILEGES;
> EXIT;
> ```

### 4. ログイン確認

設定後は `sudo` なしでもパスワードを求められるようになります。

```bash
mysql -u root -p

```

ここで先ほど設定したパスワードを入力してログインできれば成功です。

### 5. 開発用データベースの作成
```sql
-- ログイン（パスワードを求められます）
mysql -u root -p

-- データベース作成
CREATE DATABASE webapp_db;
USE webapp_db;
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY,name VARCHAR(45) NOT NULL);
INSERT INTO users (name) VALUES ('Test Name');
```

### 6. Backendへのライブラリ追加

FastAPIからMySQLを操作するために、**uv** を使って接続用ライブラリをインストールします。

```powershell
cd ~/workdir/webapp/backend
# SQLAlchemy(ORM)と接続用ドライバ、暗号化ライブラリを追加
uv add sqlalchemy pymysql cryptography
```

### 7. 環境変数の設定
プロジェクトルート（`backend/`）に `.env` ファイルを作成し、接続情報を記述します。  
`YOUR_PASSWORD` の部分は手順3で設定したパスワードに置き換えてください。
```text
# backend/.env
DB_PASSWORD=YOUR_PASSWORD
DATABASE_URL=mysql+pymysql://root:${DB_PASSWORD}@localhost:3306/webapp_db
```

### 8. 環境変数の有効化
Pythonで `.env` を読み込むために `python-dotenv` を使用します。
```powershell
uv add python-dotenv
```

**実装例 (`main.py`)**:
```python
import os
from dotenv import load_dotenv

# アプリ起動時に一番最初に行う
load_dotenv()

# os.getenv()で値を取得する
db_url = os.getenv("DATABASE_URL")
```

---

## Web Server: nginx のインストール

### 1. インストール

ターミナルで以下のコマンドを実行します。
```bash
sudo apt update
sudo apt install nginx -y
```

### 2. nginxの起動
```bash
sudo systemctl start nginx

# OS起動時の自動起動も有効にする場合
sudo systemctl enable nginx
```

### 3. リバースプロキシの設定

LinuxのNginxは、設定ファイルを `/etc/nginx/sites-available/` で管理するのが一般的です。

```bash
# 新しい設定ファイルを作成
sudo vi /etc/nginx/sites-available/webapp.conf

```

**設定内容:**

```nginx
server {
    listen 80;
    server_name localhost;

    # フロントエンド (Vite)
    location / {
        proxy_pass http://127.0.0.1:5173;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
    }

    # バックエンド (FastAPI)
    location /api {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

```

### 4. 設定の有効化と再起動

作成したファイルを有効な設定としてリンクし、Nginxをリフレッシュします。

```bash
# デフォルトの設定を無効化
sudo rm /etc/nginx/sites-enabled/default

# 作成した設定を有効化
sudo ln -s /etc/nginx/sites-available/webapp.conf /etc/nginx/sites-enabled/

# 構文チェック
sudo nginx -t

# 再起動して反映
sudo systemctl restart nginx

```

### 5. 動作確認
* **前提**: React(frontend)サーバー, FastAPI(backend)サーバーが起動している状態
* **確認**: ブラウザで [http://localhost](http://localhost) を開き、ViteとReactのロゴが表示されれば成功です。

### 6. nginxの停止
```bash
sudo systemctl stop nginx

```

---

## Docker のインストール
### 1. 古いバージョンの削除

もし以前に古いDockerがインストールされている場合は、競合を避けるためにまず削除します（初めての場合は飛ばしてもOK）

```bash
sudo apt-get remove docker docker-engine docker.io containerd runc

```

### 2. インストール前の準備

リポジトリを安全に追加するために必要なパッケージをインストールします。

```bash
sudo apt-get update
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

```

### 3. Docker公式のGPGキーとリポジトリの追加

Dockerの公式リポジトリをシステムに登録します。

```bash
# GPGキーの追加
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# リポジトリの設定
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

```

### 4. Docker Engineのインストール

リポジトリを更新し、最新版をインストールします。

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

```

### 5. 動作確認

インストールが成功したか、Hello Worldコンテナを動かして確認します。  
「Hello from Docker!」が表示されれば成功です。

```bash
sudo docker run hello-world

```
---

## Dockerコンテナ化
### 1. ディレクトリ構成

プロジェクトのルート（`webapp/`）を以下の構成にします。  
新規追加のファイルについては手順2以降に内容を記載します。

```text
webapp/
├── docker-compose.yml
├── .env                          <-- backend/.envをwebapp配下に移動
├── backend/
│   ├── Dockerfile                <-- 新規追加
│   ├── main.py
│   └── pyproject.toml / requirements.txt
├── frontend/
│   ├── Dockerfile                <-- 新規追加
│   └── (Reactファイル一式)
├── db/
│   └── init/
│       └── 01_create_tables.sql  <-- 新規追加
└── nginx/
    └── default.conf              <-- 新規追加

```

---

### 2. 各サービスの Dockerfile 作成
コンテナの基盤となるOSやミドルウェア、アプリの実行環境を構築するための手順書（Dockerfile）を作成します。  

#### **Backend (FastAPI)**
```dockerfile
# Pythonとuvがインストール済みの公式イメージを使用
FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim

# 作業ディレクトリの設定
WORKDIR /app

# 依存関係のコピーとインストール（キャッシュを活かすため先に実行）
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen

# ソースコードのコピー
COPY . .

# ポートの開放
EXPOSE 8000

# サーバーの起動（--host 0.0.0.0 が必須）
CMD ["uv", "run", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

```

#### **Frontend (Vite/React)**

```dockerfile
FROM node:20-slim

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host"]

```
---

### 3. MySQL 初期化用クエリファイル作成(01_create_tables.sql)

MySQL起動後に実行する初期化用クエリファイルを作成します。  
このファイルに記載されたクエリは初回起動時にのみ実行され、2回目以降の起動では実行されません。

```MySQL
CREATE DATABASE IF NOT EXISTS webapp_db;
USE webapp_db;
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY,name VARCHAR(45) NOT NULL);
INSERT INTO users (name) VALUES ('Test Name');
```
---

### 4. Nginx 設定ファイルの作成 (nginx/default.conf)
ブラウザからのリクエストを、frontend, backendの各コンテナへ正しく振り分けるために設定ファイル（nginx/default.conf）を作成します。
```nginx
server {
    listen 80;

    location / {
        proxy_pass http://frontend:5173;
    }

    location /api/ {
        proxy_pass http://backend:8000/api/;
    }

    location /docs {
        proxy_pass http://backend:8000/docs;
    }

    location /openapi.json {
        proxy_pass http://backend:8000/openapi.json;
    }
}

```

### 5.vite.config.js の設定 (vite.config.js)
Docker環境（Nginx経由）でフロントエンドを表示させるために、ホスト名の許可設定を追加します。
```vite.config.js
export default defineConfig({
  plugins: [react()],
  server: {                      #追加
    allowedHosts: ['frontend'],  #追加
  },                             #追加
})
```

### 6. Docker Compose の作成 (docker-compose.yml)
複数のコンテナの構成や連携設定をまとめて定義・管理するファイル（docker-compose.yml）を作成します。

```yaml
services:
  backend:
    build: ./backend
    volumes:
      - ./backend:/app
    ports:
      - "8000:8000"
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy  # DBが「準備完了」になるまで待つ

  frontend:
    build: ./frontend
    volumes:
      - ./frontend:/app
      - /app/node_modules
    ports:
      - "5173:5173"
    depends_on:
      - backend

  db:
    image: mysql:8.0
    container_name: mysql_db
    restart: always
    environment:
      - MYSQL_DATABASE=webapp_db
      - MYSQL_ROOT_PASSWORD=${DB_PASSWORD}
    ports:
      - "3307:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./db/init:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${DB_PASSWORD}"]
      interval: 5s
      timeout: 5s
      retries: 5

  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - backend
      - frontend

volumes:
  mysql_data:
```

---

### 7. 起動と停止
以下のコマンドで一括起動、一括停止します。

#### 起動
```bash
# ビルドしてバックグラウンド起動
sudo docker compose up -d --build

```
> 初回や設定変更時は `--build` が必要ですが、2回目以降でプログラムの変更がない場合は `sudo docker compose up -d` だけで素早く起動できます。


#### **動作確認用URL**

* **アプリ全体**: [http://localhost](http://localhost)
* **ドキュメント**: [http://localhost/docs](http://localhost/docs)

#### 停止

```bash
# コンテナを停止・削除
sudo docker compose down

```
> データベースのデータ自体を完全にリセットしたい時のみ、`sudo docker compose down -v`（ボリューム削除オプション）を使用します。

---