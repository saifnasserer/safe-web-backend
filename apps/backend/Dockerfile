FROM node:22-alpine AS base

FROM base AS builder
RUN apk add --no-cache libc6-compat python3 make g++
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM base AS runner
RUN apk add --no-cache libc6-compat
ENV NODE_ENV=production
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 medusa
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY --from=builder --chown=medusa:nodejs /app/.medusa/server /app/.medusa/server
USER medusa
EXPOSE 9000
ENV PORT=9000
WORKDIR /app/.medusa/server
CMD ["/app/node_modules/.bin/medusa", "start"]
