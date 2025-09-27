# Solana_metric
Python CLI-инструмент token2tweet, который по адресу токена Solana (Solscan) получает базовые метрики
# token2tweet

Small CLI tool to fetch basic token data (Solana / Solscan) and generate a short Twitter-style template post
following the "360° quick report" format.

## Features
- Fetch token metrics from Solscan (or a placeholder API)
- Build a concise tweet-template (≤280 chars) with contract, MC, holders, thesis and risks
- CLI usage and optional copy-to-clipboard

## Requirements
- Python 3.10+
- Optional: `xclip`/`pbcopy` for clipboard support on Linux/macOS

## Install
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
Usage
bash
Code kopieren
# basic
python -m token2tweet.cli --address 61V8vBaqAGMpgDQi4JcAwo1dmBGHsyhzodcPqnEVpump

# with custom API endpoint (if you run a proxy or have API key)
python -m token2tweet.cli --address <TOKEN_ADDR> --api-url "https://api.example.com/solscan/token" --api-key "XXX"

# copy result to clipboard (if supported)
python -m token2tweet.cli --address <TOKEN_ADDR> --copy
Testing
bash
Code kopieren
pytest
Notes
This tool is a template. Verify data sources and adapt API endpoints as needed.

Do NOT hardcode any secret API keys in the repo.

yaml
Code kopieren

---

### requirements.txt
requests>=2.28
python-dotenv>=1.0
pytest>=7.0
pyperclip>=1.8 ; platform_system != "Linux" or True

yaml
Code kopieren

> Примечание: `pyperclip` попытается использовать доступные буферные утилиты; на Linux для автоматического копирования может потребоваться `xclip` или `xsel`.

---

### .gitignore
pycache/
.venv/
.env
*.pyc
.DS_Store

yaml
Code kopieren

---

### token2tweet/__init__.py
```py
__version__ = "0.1.0"
