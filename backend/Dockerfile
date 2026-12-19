# syntax=docker/dockerfile:1
# Build context is the repository root (npm workspaces).

FROM node:20-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
COPY backend/package.json backend/
COPY frontend/package.json frontend/
RUN npm ci --workspace=luma-hearts-backend --include-workspace-root=false

FROM deps AS prod-deps
RUN npm ci --workspace=luma-hearts-backend --include-workspace-root=false --omit=dev

FROM deps AS build
COPY package.json ./
COPY backend ./backend
RUN npm run build --workspace=luma-hearts-backend

FROM node:20-slim AS runtime
# FFmpeg is required for video thumbnail generation.
RUN apt-get update \
    && apt-get install -y --no-install-recommends ffmpeg \
    && rm -rf /var/lib/apt/lists/*
ENV NODE_ENV=production
WORKDIR /app
COPY package.json ./
COPY backend/package.json backend/
COPY --from=prod-deps /app/node_modules ./node_modules
COPY backend/migrations backend/migrations
COPY backend/scripts backend/scripts
COPY --from=build /app/backend/dist backend/dist
EXPOSE 4000
# Applies pending migrations (idempotent), then starts the API.
CMD ["sh", "-c", "node backend/scripts/init-db.js && node backend/dist/index.js"]
