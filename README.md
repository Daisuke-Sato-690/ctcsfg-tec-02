# ctcsfg-tec-02
ECS上でPythonアプリケーションをGitHub Actionsから自動デプロイする検証用リポジトリです。

## ディレクトリ構成

```text
.
├── src/                 # アプリケーション (FastAPI / CLI)
│   └── main.py
├── tests/               # ユニットテスト
│   └── test_main.py
├── infra/               # ECSタスク定義などのインフラ定義
│   └── task-definition.json
├── docs/                # ドキュメント
├── .github/workflows/   # GitHub Actions (pr-check / deploy)
├── Dockerfile
└── requirements.txt
```

## エンドポイント

- `GET /health`: ALBヘルスチェック用（`{"status":"ok"}`）
- `GET /`: アプリケーション応答（`{"message":"hello"}`）

## ローカル実行

```powershell
python -m pip install -r requirements.txt
uvicorn main:app --app-dir src --host 0.0.0.0 --port 8000
```

## テスト実行

```powershell
$env:PYTHONPATH = "src"
python -m unittest discover -s tests -v
```

## コンテナ実行

```powershell
docker build -t ctcsfg-tec-02 .
docker run --rm -p 8000:8000 ctcsfg-tec-02
```

CI/CDのAWS・GitHub設定は [docs/cicd/README.md](docs/cicd/README.md) を参照してください。