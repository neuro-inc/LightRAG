ARG LIGHTRAG_IMAGE=ghcr.io/hkuds/lightrag:v1.5.8@sha256:a7c3b98cd3f46a63c339d186b52d2048661b5de0c1297637b414119633d6248c
FROM ${LIGHTRAG_IMAGE}

LABEL org.opencontainers.image.source="https://github.com/neuro-inc/LightRAG"

RUN uv pip install --python /app/.venv/bin/python --no-cache "sentry-sdk==2.71.0"

COPY --chown=lightrag:lightrag lightrag_sentry.py /app/lightrag_sentry.py
COPY check_base.py /tmp/check_base.py
RUN PYTHONPATH=/app python /tmp/check_base.py && rm /tmp/check_base.py

CMD ["python", "-m", "lightrag_sentry"]
