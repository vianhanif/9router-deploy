# syntax=docker/dockerfile:1.7
ARG NODE_IMAGE=node:22.23.4-alpine

# ---- Stage 1: fetch source from master ----
FROM ${NODE_IMAGE} AS source
ARG NINEROUTER_REPO=https://github.com/vianhanif/9router.git
ARG NINEROUTER_VERSION=master
RUN apk add --no-cache git
WORKDIR /app
# Fetch by ref (branch name or commit SHA). Using git init + fetch supports
# both, so CI can pass a resolved SHA to bust the clone-layer cache.
RUN git init /app/source && \
    cd /app/source && \
    git remote add origin ${NINEROUTER_REPO} && \
    git fetch --depth 1 origin ${NINEROUTER_VERSION} && \
    git checkout FETCH_HEAD

# ---- Stage 2: build ----
FROM ${NODE_IMAGE} AS builder
WORKDIR /app
RUN apk --no-cache upgrade && apk --no-cache add python3 make g++ linux-headers

COPY --from=source /app/source/package.json ./
# Prefer IPv4 for DNS: the VPS returns AAAA but has no working IPv6, so node-gyp's
# native build (better-sqlite3) ETIMEDOUTs on the IPv6 attempt during cold builds.
# Same fix as src/9router-api/Dockerfile (PR #9).
ENV NODE_OPTIONS=--dns-result-order=ipv4first
# Fix arborist crash ("edgesOut") in npm 10.9.8 by upgrading to stable 11.x.
#
# NOTE: upstream `vianhanif/9router` ships NO `package-lock.json`, so `npm ci`
# (the deterministic path) is impossible here — there is no lock to copy or
# respect. `npm install` resolves floating ranges every build, and npm treats
# `optionalDependencies` as best-effort: a fetch hiccup silently drops them,
# which then fails the Next build with
#   Module not found: Can't resolve '@aws-sdk/credential-providers'
# (deploy run 52373323143). Retries widen the fetch window; the explicit
# repair below re-installs the two optional deps the build/runtime really need
# and fails loudly if that also fails, instead of dying later in webpack.
RUN npm install -g npm@11 && \
    npm install --no-audit --no-fund \
      --fetch-retries=5 --fetch-retry-factor=2 \
      --fetch-retry-mintimeout=10000 --fetch-retry-maxtimeout=120000 \
      --fetch-timeout=300000
# ponytail: repair-guard for optionalDependencies, not a real lock. Remove once
# upstream 9router commits a package-lock.json — then switch to `npm ci`.
RUN for p in @aws-sdk/credential-providers better-sqlite3; do \
      node -e "require.resolve('$p')" 2>/dev/null || \
      npm install --no-save --no-audit --no-fund \
        --fetch-retries=5 --fetch-retry-maxtimeout=120000 "$p"; \
    done

# Install lazy-runtime deps (wreq-js, playwright-core) in isolated dir
# for later copying to runner. These are loaded by lazyRuntime.js via createRequire
# and omitted by Next standalone tracing, causing 502 in OpenCode Free.
# See https://github.com/decolua/9router/issues/5245
RUN mkdir -p /opt/lazy-runtime && cd /opt/lazy-runtime && npm init -y >/dev/null && \
    npm install --no-save \
      --registry="${NPM_REGISTRY}" \
      --fetch-retries=5 \
      --fetch-retry-factor=2 \
      --fetch-retry-mintimeout=10000 \
      --fetch-retry-maxtimeout=120000 \
      --fetch-timeout=300000 \
      wreq-js playwright-core

COPY --from=source /app/source ./
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

# ---- Stage 3: runner ----
FROM ${NODE_IMAGE} AS runner
WORKDIR /app
LABEL org.opencontainers.image.title="9router"
ENV NODE_ENV=production \
    PORT=20128 \
    HOSTNAME=0.0.0.0 \
    NEXT_TELEMETRY_DISABLED=1 \
    DATA_DIR=/app/data

COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/custom-server.js ./custom-server.js
COPY --from=builder /app/open-sse ./open-sse
# Next file tracing can omit sibling files; MITM runs server.js as a separate process.
COPY --from=builder /app/src/mitm ./src/mitm
# Standalone node_modules may omit deps only required by the MITM child process.
COPY --from=builder /app/node_modules/node-forge ./node_modules/node-forge
# node-machine-id is createRequire-loaded at runtime; tracing omits it.
COPY --from=builder /app/node_modules/node-machine-id ./node_modules/node-machine-id
# Ensure `next` is available at runtime in case tracing did not include it.
COPY --from=builder /app/node_modules/next ./node_modules/next
# sql.js loads dist/sql-wasm.wasm by path at runtime; tracing only follows JS imports,
# so the last-resort DB driver would abort with ENOENT on the missing binary.
COPY --from=builder /app/node_modules/sql.js ./node_modules/sql.js

# Lazy-runtime deps (wreq-js, playwright-core) are loaded at runtime and omitted by tracing.
# See https://github.com/decolua/9router/issues/5245
COPY --from=builder /opt/lazy-runtime/node_modules/. ./node_modules/

RUN mkdir -p /app/data && chown -R node:node /app && \
  mkdir -p /app/data-home && chown node:node /app/data-home && \
  ln -sf /app/data-home /root/.9router 2>/dev/null || true

# Fix permissions at runtime (handles mounted volumes)
RUN apk --no-cache upgrade && apk --no-cache add su-exec ffmpeg && \
  printf '#!/bin/sh\nchown -R node:node /app/data /app/data-home 2>/dev/null\nexec su-exec node "$@"\n' > /entrypoint.sh && \
  chmod +x /entrypoint.sh

EXPOSE 20128

ENTRYPOINT ["/entrypoint.sh"]
CMD ["node", "custom-server.js"]
