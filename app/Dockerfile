FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# mysqlclient のビルドに必要なパッケージ
RUN apt-get update && apt-get install -y --no-install-recommends \
        build-essential pkg-config default-libmysqlclient-dev \
    && rm -rf /var/lib/apt/lists/*

# WSL のユーザ(通常 UID=1000)に合わせ、bind mount 上のファイルが root 所有にならないようにする
ARG UID=1000
ARG GID=1000
RUN groupadd -g ${GID} dev && useradd -m -u ${UID} -g ${GID} dev

WORKDIR /code
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

USER dev
