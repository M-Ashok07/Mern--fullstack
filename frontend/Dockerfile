# ========================
# 1️⃣ Base image for building
# ========================
FROM node:22-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the app
COPY . .

# Build the app (for production)
RUN npm run build


# ========================
# 2️⃣ Stage for development (optional)
# ========================
FROM node:22-alpine AS dev

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# Expose Vite's default dev port
EXPOSE 5173

# Use the dev server (with 0.0.0.0 binding)
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]


# ========================
# 3️⃣ Stage for production serving
# ========================
FROM node:22-alpine AS prod

WORKDIR /app

COPY --from=builder /app/dist ./dist

# Install lightweight static server
RUN npm install -g serve

EXPOSE 5173

# Serve the built app
CMD ["serve", "-s", "dist", "-l", "5173"]
