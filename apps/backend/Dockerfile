FROM oven/bun:1 AS base
WORKDIR /app

# Copy dependency dulu
COPY package.json bun.lock ./
COPY apps/backend/package.json ./apps/backend/
COPY packages/shared/package.json ./packages/shared/

RUN bun install

# Baru copy semua source (termasuk prisma)
COPY apps/backend ./apps/backend
COPY packages/shared ./packages/shared

WORKDIR /app/apps/backend

# Generate manual
RUN bunx prisma generate --schema=./prisma/schema.prisma

EXPOSE 3000
CMD ["bun", "run", "src/index.ts"]