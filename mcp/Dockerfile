ARG DOCKER_REGISTRY_PREFIX=
FROM ${DOCKER_REGISTRY_PREFIX}python:3.12-slim

ARG PIP_INDEX_URL=https://pypi.org/simple

WORKDIR /app

COPY pyproject.toml README.md ./
COPY iot_mcp ./iot_mcp

RUN pip install --no-cache-dir -i "${PIP_INDEX_URL}" .

ENV IOT_MCP_TRANSPORT=streamable-http \
    IOT_MCP_HOST=0.0.0.0 \
    IOT_MCP_PORT=8000

EXPOSE 8000

CMD ["iot-mcp"]
