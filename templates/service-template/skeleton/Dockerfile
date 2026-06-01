# Golden-path Dockerfile: small, non-root, healthchecked.
FROM python:3.12-slim

WORKDIR /app
COPY . .
RUN pip install --no-cache-dir flask

RUN useradd --create-home appuser
USER appuser

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/health')" || exit 1

CMD ["python", "app.py"]
