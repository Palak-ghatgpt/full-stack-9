npx create-react-app react-docker-app
cd react-docker-app
import React from "react";
import "./App.css";

function App() {
  return (
    <div className="App">
      <h1>🚀 React + Docker + Nginx</h1>
      <p>This React app is running in a Docker container using a multi-stage build!</p>
    </div>
  );
}

export default App;
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>React Docker App</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
  </body>
</html>
# =========================
# 1️⃣ Stage 1: Build React App
# =========================
FROM node:18-alpine AS build

# Set working directory
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the app
COPY . .

# Build the production-ready React app
RUN npm run build


# =========================
# 2️⃣ Stage 2: Serve via Nginx
# =========================
FROM nginx:alpine

# Copy built React files from previous stage
COPY --from=build /app/build /usr/share/nginx/html

# Expose port 80
EXPOSE 80

# Run Nginx
CMD ["nginx", "-g", "daemon off;"]
node_modules
build
.git
.gitignore
Dockerfile
.dockerignore
npm-debug.log
docker build -t react-docker-app .
docker run -d -p 80:80 react-docker-app
docker images
