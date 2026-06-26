# backend/Dockerfile
FROM node:20-alpine AS base
WORKDIR /app

# Install openssl — required by Prisma on Alpine
RUN apk add --no-cache openssl

# ── Dependencies ──────────────────────────────────────────────
FROM base AS deps
COPY package*.json ./
# Install all deps (needed for prisma generate in builder stage)
RUN npm ci

# ── Build ─────────────────────────────────────────────────────
FROM base AS builder
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npx prisma generate
RUN npm run build

# ── Production image ──────────────────────────────────────────
FROM base AS runner
ENV NODE_ENV=production

# Install wget for healthcheck
RUN apk add --no-cache wget

# Install only production deps fresh (smaller image)
COPY package*.json ./
RUN npm ci --only=production

# Copy prisma engine binaries + schema
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=builder /app/node_modules/@prisma ./node_modules/@prisma
COPY --from=builder /app/dist ./dist
COPY prisma ./prisma
COPY package.json ./

RUN addgroup -g 1001 -S nodejs && adduser -S nestjs -u 1001
USER nestjs

EXPOSE 4000

# Run migrations then start
CMD ["sh", "-c", "npx prisma migrate deploy && node dist/main"]
