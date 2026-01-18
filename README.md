python -m venv env
source env/bin/activate
pip install "fastapi[standard]"
pip install "sqlalchemy[asyncio]" asyncpg
fastapi dev main.py
pip freeze > requeriments.txt
