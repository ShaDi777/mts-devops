FROM python:3.11-slim

WORKDIR /app

COPY dist/ /app/dist/

RUN pip install --no-cache-dir --find-links=/app/dist/vendor /app/dist/*.whl

EXPOSE 8080

CMD ["server"]
