# llm-proofreader

llm-proofreaderは、文書ファイルをLLMによって校閲するPythonモジュールです。

## 開発環境

- Windows 11
- Python 3.14.4
- uv

## 環境構築方法

```sh
# uv下準備
uv self update
uv pip install --upgrade pip

# Pythonインストール・バージョン固定
uv python install 3.14.4
uv python pin 3.14.4

# 仮想環境構築
uv venv .venv
uv sync

# 開発用の仮想環境とする場合
uv sync --extra dev

# リリース用の仮想環境とする場合
uv sync --extra release
```
