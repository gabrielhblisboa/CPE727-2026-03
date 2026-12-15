# Build from the repository root:
#   docker build -f src/experiments/FastCaloComparison/Dockerfile -t fastcalo-comparison .
FROM python:3.13-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends locales \
    && sed -i 's/^# *pt_BR.UTF-8/pt_BR.UTF-8/' /etc/locale.gen \
    && locale-gen \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace
COPY src ./src
WORKDIR /workspace/src/experiments/FastCaloComparison
RUN pip install --no-cache-dir -r requirements.txt

CMD ["./run_all.sh"]
