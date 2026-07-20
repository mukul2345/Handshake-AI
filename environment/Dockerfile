FROM python:3.11-slim@sha256:a4a7f05809ce9a8b139c8eb01eb040c5ff4c3b7729221cd8b3f1c9c7336a9926

RUN pip install --no-cache-dir pytest==8.4.1 pytest-json-ctrf==0.3.5

WORKDIR /app

COPY access.log /app/access.log