# Backend Analytics - Dockerfile
# FastAPI + uvicorn para tracking de visitas

FROM python:3.15-slim

LABEL org.opencontainers.image.authors="Jose Hernan Varela"
LABEL org.opencontainers.image.source="https://github.com/jhernan33/portfolio-devapis"
LABEL description="CV Analytics API - FastAPI"

# Variables de entorno
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# Usuario de sistema sin shell ni home. El servicio acepta escrituras públicas
# en /api/track: si algo escapa del proceso, que no sea root. Se crea antes de
# copiar nada para que la capa no cambie con cada edición del código.
RUN useradd --system --no-create-home --shell /usr/sbin/nologin app

WORKDIR /app

# Usar binarios en slim y retirar pip y sus dependencias internas al terminar.
# En ejecución, el servicio no instala paquetes.
COPY requirements.txt .
RUN python -m pip install --only-binary=:all: -r requirements.txt \
    && python -m pip check \
    && python -m pip uninstall -y pip

# Copiar código
#
# La migración va en la imagen a propósito: se ejecuta con
# `docker compose exec analytics-api python /app/migrar_user_agents.py`, y
# tenerla dentro evita el `docker cp` a mano justo cuando hay que tocar datos
# de producción. No se ejecuta sola: es un script, no parte del arranque.
COPY main.py mantenimiento.py migrar_user_agents.py depurar_visitas.py ./
COPY app/ ./app/
# El esquema vive en migrations/ y se aplica al arrancar. Sin esta línea el
# contenedor levanta contra una base sin tabla y falla en la primera visita.
COPY migrations/ ./migrations/

# Health check
HEALTHCHECK --interval=30s --timeout=10s --retries=3 --start-period=10s \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"

# Exponer puerto
EXPOSE 8000

# A partir de aquí todo corre como `app`. El código se copió como root y es
# solo lectura para este usuario: el servicio no escribe en disco
# (PYTHONDONTWRITEBYTECODE evita incluso los .pyc), y el compose monta el
# sistema de ficheros como read_only.
USER app

# Comando de inicio
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--proxy-headers"]
