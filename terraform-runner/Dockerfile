# renovate: datasource=docker depName=hashicorp/terraform
FROM hashicorp/terraform:1.12.2@sha256:f5ac787eee9d292b6a3b97d40f04019ce08189d356233fc73d5ec7ef8529cce2
# renovate: datasource=pypi depName=ansible-core
ARG ANSIBLE_CORE_VERSION=2.21.1
COPY --from=ghcr.io/astral-sh/uv:0.11.23 /uv /usr/local/bin/uv
RUN apk upgrade --no-cache libexpat \
    && apk add --no-cache bash git openssh-client python3 py3-pip \
    && pip3 install --break-system-packages --no-cache-dir ansible-core==${ANSIBLE_CORE_VERSION}
WORKDIR /workspace
