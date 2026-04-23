# Stage 1 — build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json .
RUN npm install --production

# Stage 2 — imagem final (menor)
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["node", "index.js"]