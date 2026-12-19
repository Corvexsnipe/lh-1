# syntax=docker/dockerfile:1
# Build context is the repository root (npm workspaces).

FROM node:20-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
COPY backend/package.json backend/
COPY frontend/package.json frontend/
RUN npm ci --workspace=luma-hearts-frontend --include-workspace-root=false

FROM deps AS build
COPY package.json ./
COPY frontend ./frontend
# NEXT_PUBLIC_API_URL is inlined at build time. /api keeps API calls
# same-origin; the rewrite in next.config.ts proxies them to the backend.
ARG NEXT_PUBLIC_API_URL=/api
ARG BACKEND_INTERNAL_URL=http://backend:4000
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
ENV BACKEND_INTERNAL_URL=$BACKEND_INTERNAL_URL
RUN npm run build --workspace=luma-hearts-frontend

FROM node:20-slim AS runtime
ENV NODE_ENV=production \
    PORT=3000 \
    HOSTNAME=0.0.0.0
WORKDIR /app
COPY --from=build /app/frontend/.next/standalone ./
COPY --from=build /app/frontend/.next/static ./frontend/.next/static
COPY --from=build /app/frontend/public ./frontend/public
EXPOSE 3000
CMD ["node", "frontend/server.js"]
