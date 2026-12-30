FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    STALL_NAME="Warung Selera Jalanan" \
    PORT=8080

WORKDIR /app

# Dependencies first: this layer stays cached when only the source changes
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Non-root user that owns the folder where orders.db is stored
RUN useradd --uid 10001 --no-create-home stall \
    && mkdir /data \
    && chown stall /data

COPY . .

USER stall
EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import os, urllib.request as u; u.urlopen('http://127.0.0.1:' + os.environ['PORT'] + '/health', timeout=2)"]

# gunicorn listens on 0.0.0.0:$PORT by itself when PORT is set.
# One worker: the app holds one MQTT connection and the latest readings in memory.
CMD ["gunicorn", "--workers", "1", "--threads", "8", "--worker-tmp-dir", "/dev/shm", "app:app"]
