FROM node:24-bookworm-slim

ARG OPEN_MERCATO_REPO=https://github.com/open-mercato/open-mercato.git
ARG OPEN_MERCATO_REF=main

ENV HOME=/root
ENV NPM_CONFIG_CACHE=/root/.npm
ENV APP_URL=http://localhost:3000
ENV NEXT_PUBLIC_APP_URL=http://localhost:3000
ENV JWT_SECRET=sandbox-dev-jwt-secret
ENV AUTH_SECRET=sandbox-dev-auth-secret
ENV AUTO_SPAWN_WORKERS=false
ENV AUTO_SPAWN_SCHEDULER=false
ENV TENANT_DATA_ENCRYPTION_FALLBACK_KEY=dev-tenant-encryption-fallback-key-32chars
ENV DATABASE_URL=postgresql://sandbox:sandbox@localhost:5432/sandbox

RUN apt-get update \
  && apt-get install -y --no-install-recommends git ca-certificates \
  && rm -rf /var/lib/apt/lists/*

WORKDIR /seed/workspace/app

RUN corepack enable

RUN git clone --depth 1 --branch "${OPEN_MERCATO_REF}" "${OPEN_MERCATO_REPO}" /seed/workspace/app

RUN cp /seed/workspace/app/apps/mercato/.env.example /seed/workspace/app/apps/mercato/.env \
  && printf '%s\n' "${APP_URL}" > /tmp/app-url \
  && printf '%s\n' "${NEXT_PUBLIC_APP_URL}" > /tmp/public-app-url \
  && printf '%s\n' "${JWT_SECRET}" > /tmp/jwt-secret \
  && printf '%s\n' "${AUTH_SECRET}" > /tmp/auth-secret \
  && printf '%s\n' "${DATABASE_URL}" > /tmp/database-url \
  && printf '%s\n' "${TENANT_DATA_ENCRYPTION_FALLBACK_KEY}" > /tmp/tenant-key \
  && sed -i "s|^APP_URL=.*|APP_URL=$(cat /tmp/app-url)|" /seed/workspace/app/apps/mercato/.env \
  && sed -i "s|^NEXT_PUBLIC_APP_URL=.*|NEXT_PUBLIC_APP_URL=$(cat /tmp/public-app-url)|" /seed/workspace/app/apps/mercato/.env \
  && sed -i "s|^JWT_SECRET=.*|JWT_SECRET=$(cat /tmp/jwt-secret)|" /seed/workspace/app/apps/mercato/.env \
  && sed -i "s|^AUTH_SECRET=.*|AUTH_SECRET=$(cat /tmp/auth-secret)|" /seed/workspace/app/apps/mercato/.env \
  && sed -i "s|^DATABASE_URL=.*|DATABASE_URL=$(cat /tmp/database-url)|" /seed/workspace/app/apps/mercato/.env \
  && if grep -q '^TENANT_DATA_ENCRYPTION_FALLBACK_KEY=' /seed/workspace/app/apps/mercato/.env; then \
       sed -i "s|^TENANT_DATA_ENCRYPTION_FALLBACK_KEY=.*|TENANT_DATA_ENCRYPTION_FALLBACK_KEY=$(cat /tmp/tenant-key)|" /seed/workspace/app/apps/mercato/.env; \
     else \
       printf 'TENANT_DATA_ENCRYPTION_FALLBACK_KEY=%s\n' "$(cat /tmp/tenant-key)" >> /seed/workspace/app/apps/mercato/.env; \
     fi \
  && rm -f /tmp/app-url /tmp/public-app-url /tmp/jwt-secret /tmp/auth-secret /tmp/database-url /tmp/tenant-key

RUN corepack yarn install \
  && corepack yarn build:packages \
  && corepack yarn generate \
  && corepack yarn build:packages \
  && touch /seed/workspace/.open-mercato-deps-installed \
  && touch /seed/workspace/.open-mercato-artifacts-ready \
  && printf '%s\n' 'node24-bookworm-slim' > /seed/workspace/.open-mercato-runtime \
  && chown -R 1000:1000 /seed/workspace \
  && chmod -R u+rwX,g+rwX /seed/workspace
