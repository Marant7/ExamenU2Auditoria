# backend/Dockerfile (Versión con Ingesta Integrada)

FROM python:3.12-slim

WORKDIR /app

# Copiamos primero el archivo de requisitos para la caché
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copiamos TODO el resto del proyecto, incluyendo la carpeta 'knowledge_base'
COPY . .

# --- SETUP: primero la BD, luego la ingesta ---
# La BD se crea antes para evitar conflictos con SQLite de ChromaDB
RUN python database_setup.py

RUN python ingest.py

# El comando para iniciar la API (esto no cambia)
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]