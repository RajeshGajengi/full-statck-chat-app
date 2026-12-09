# Stage 1: Install dependencies
FROM node:22-bookworm-slim AS build

WORKDIR /app

# Copy dependency files first for better layer caching
COPY package*.json ./

# Install all dependencies (including development dependencies)
RUN npm ci

# Copy application source code
COPY ../ .

RUN cd frontend
# Build application if a build script exists
RUN npm run build --if-present

# Remove development dependencies
RUN npm prune --omit=dev


# Stage 2: Production runtime
FROM node:22-bookworm-slim AS production

WORKDIR /app

# Set production environment
ENV NODE_ENV=production
ENV PORT=5001

# Copy application with correct ownership
COPY --from=build --chown=node:node /app /app

# Run application as non-root user
USER node

RUN cd /app/backend
# Application port
EXPOSE 5001

# Start application
CMD ["npm", "start"]
