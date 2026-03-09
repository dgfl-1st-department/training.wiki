# 開発環境構築ガイド

このドキュメントでは、Windows環境においてReact (Vite) と FastAPI を組み合わせた開発環境を構築する手順を説明します。

## 前提条件

* **作業ディレクトリ**: `D:\workdir\webapp` をベースとします。
* **OS**: Windows
* **Node.js**: [公式サイト](https://nodejs.org/ja/download)からLTS版をインストール済み。
* **uv**: Python本体や仮想環境を高速で管理するツール。未インストールの場合は以下を実行してください。
```powershell
# uvのインストール (Windows PowerShell用)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

```
---

## Frontend: React (Vite) のセットアップ

フロントエンドは高速なビルドツールである **Vite** を使用して構築します。

### 1. プロジェクトの作成

作業ディレクトリへ移動し、Reactプロジェクトを生成します。

```powershell
cd D:\workdir\webapp
npm create vite@latest frontend -- --template react

```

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
cd D:\workdir\webapp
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

`D:\workdir\webapp\backend\main.py`を以下の内容にします。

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
* **確認**: ブラウザで [http://127.0.0.1:8000/](http://127.0.0.1:8000) を開き、`{"message": "Hello World"}` と表示されれば成功です。
* **APIドキュメント**: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)で自動生成されたSwagger UIを確認できます。
* **停止**: `Ctrl + C`

---

## Database: MySQL のセットアップ

データの保存には **MySQL** を使用します。Windows環境ではインストーラーを使用してセットアップします。

### 1. 本体のインストール

[MySQL公式サイト](https://dev.mysql.com/downloads/installer/)から **MySQL Installer** をダウンロードし、実行します。

* **Setup Type**: `Developer Default` または `Server only` を選択。
* **Authentication Method**: `Use Strong Password Encryption` (推奨) を選択。
* **Root Password**: 任意のパスワードを設定してください。このパスワードは後ほど `.env` で使用します。

### 2. データベースとユーザーの作成

`MySQL Workbench` またはコマンドプロンプトからログインし、プロジェクト用のDBを作成します。

```sql
-- ログイン（パスワードを求められます）
mysql -u root -p

-- データベース作成
CREATE DATABASE webapp_db;
USE webapp_db;
CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY,name VARCHAR(45) NOT NULL);
INSERT INTO users (name) VALUES ('Test Name');
```

### 3. Backendへのライブラリ追加

FastAPIからMySQLを操作するために、**uv** を使って接続用ライブラリをインストールします。

```powershell
cd D:\workdir\webapp\backend
# SQLAlchemy(ORM)と接続用ドライバ、暗号化ライブラリを追加
uv add sqlalchemy pymysql cryptography
```

### 4. 環境変数の設定

プロジェクトルート（`backend/`）に `.env` ファイルを作成し、接続情報を記述します。

```text
# backend/.env
DATABASE_URL=mysql+pymysql://root:設定したパスワード@localhost:3306/webapp_db
```

### 5. 環境変数の有効化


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

1. [nginx公式サイト (Mainline/Stable)](https://nginx.org/en/download.html) から **nginx/Windows-x.x.x** をダウンロードします。
2. 任意のディレクトリ（例: `D:\workdir\webapp\nginx`）に解凍します。

### 2. nginxの起動
nginxを配置したディレクトリをコマンドプロンプトで開き、以下のコマンドを実行します。
```powershell
start nginx
```

### 3. 動作確認
1. ブラウザで [http://localhost](http://localhost) にアクセスします。
2. 画面に **「Welcome to nginx!」** と表示されれば正常に動作しています。

### 4. nginxの停止
nginxを配置したディレクトリをコマンドプロンプトで開き、以下のコマンドを実行します。
```powershell
nginx -s stop
```