### 前提
以下は D:\workdir\webapp 配下を作業ディレクトリとした場合の例
  
  
### Reactの環境構築(windows)


・Node.jsをインストール  
[https://nodejs.org/ja/download](https://nodejs.org/ja/download)
  
・axios(FastAPIとデータをやり取りするためのライブラリ)のインストール  
`npm install axios`
  
・Reactプロジェクトの作成（下記はfrontendという名前で作成する場合の例）  
`npm create vite@latest frontend -- --template react`
  
・作成したフォルダへ移動  
`cd frontend`
  
・依存関係のインストール  
`npm install`
  
・サーバーの起動  
`npm run dev`  
→ ブラウザで http://localhost:5173/ を開き、ViteとReactのロゴ、カウントボタンが表示されることを確認  
→ 停止させる場合はCtrl+C  

***

### FastAPIの環境構築(windows)  
・ディレクトリ作成  
`mkdir D:\workdir\webapp\backend`  
`cd D:\workdir\webapp\backend`  
  
・venv作成  
`python -m venv venv`  
  
・venvのactivate(activateは毎回必要)  
`.\venv\Scripts\activate`  

・FastAPIとuvicornのインストール  
`pip install fastapi uvicorn`  

・D:\workdir\webapp\backend配下にmain.pyを作成
```
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}`
```

・サーバーの起動  
`uvicorn main:app --reload`  
→ ブラウザから http://127.0.0.1:8000 を開き、Hello Worldが表示されていることを確認  
→ 停止させる場合はCtrl+C  