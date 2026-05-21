FROM python:3.12-slim

WORKDIR /app

ARG SAGE_INVEST_PIP_SPEC=
ARG SAGE_DEBIAN_MIRROR=http://mirrors.cloud.tencent.com/debian
ARG SAGE_DEBIAN_SECURITY_MIRROR=http://mirrors.cloud.tencent.com/debian-security
ARG SAGE_PIP_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple

ENV CPLUS_INCLUDE_PATH=/usr/include/gdal
ENV C_INCLUDE_PATH=/usr/include/gdal

COPY requirements.txt ./
RUN pip install --no-cache-dir -i "$SAGE_PIP_INDEX_URL" -r requirements.txt
RUN if [ -n "$SAGE_INVEST_PIP_SPEC" ]; then \
      if [ -f /etc/apt/sources.list.d/debian.sources ]; then \
        sed -i "s|http://deb.debian.org/debian|${SAGE_DEBIAN_MIRROR}|g; s|http://deb.debian.org/debian-security|${SAGE_DEBIAN_SECURITY_MIRROR}|g" /etc/apt/sources.list.d/debian.sources; \
      else \
        sed -i "s|http://deb.debian.org/debian|${SAGE_DEBIAN_MIRROR}|g; s|http://deb.debian.org/debian-security|${SAGE_DEBIAN_SECURITY_MIRROR}|g" /etc/apt/sources.list; \
      fi && \
      apt-get update -o Acquire::Retries=5 && \
      for attempt in 1 2 3; do \
        apt-get install -y --fix-missing -o Acquire::Retries=5 --no-install-recommends \
          build-essential \
          gdal-bin \
          libgdal-dev && break; \
        if [ "$attempt" = "3" ]; then exit 1; fi; \
        apt-get clean; \
        apt-get update -o Acquire::Retries=5; \
        sleep 5; \
      done && \
      rm -rf /var/lib/apt/lists/* && \
      GDAL_VERSION="$(gdal-config --version)" && \
      pip install --no-cache-dir -i "$SAGE_PIP_INDEX_URL" "gdal==$GDAL_VERSION" && \
      pip install --no-cache-dir -i "$SAGE_PIP_INDEX_URL" "$SAGE_INVEST_PIP_SPEC"; \
    fi

COPY app ./app
COPY skills ./skills

ENV WORKSPACE_ROOT=/workspace
RUN mkdir -p /workspace/input /workspace/output /workspace/logs

EXPOSE 8001

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8001"]
