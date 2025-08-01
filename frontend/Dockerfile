FROM node:20-alpine AS builder

WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build the application
RUN npm run build

# Ensure .env file exists (even if empty) to avoid COPY errors in the next stage
RUN touch .env

# Production image
FROM node:20-alpine

WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install only production dependencies
RUN npm ci --only=production

# Copy built application from builder stage
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/next.config.mjs ./

# Create a .env file with default values needed for production
RUN echo "# Default environment variables" > .env
RUN echo "NEXT_PUBLIC_API_URL=http://api-gateway:5000" >> .env
RUN echo "NODE_ENV=production" >> .env

# Copy .env file from builder (will overwrite the defaults if it exists)
COPY --from=builder /app/.env ./.env

# Expose the port the app runs on
EXPOSE 3000

# Command to run the application
CMD ["npm", "start"]