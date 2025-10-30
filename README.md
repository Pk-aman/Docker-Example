# ExampleDocker - Docker Learning Project

A simple Node.js application created to understand and practice Docker fundamentals.

## 📝 About This Project

This is a learning project that demonstrates how to containerize a basic Node.js web application using Docker. The application is a simple Express.js server that serves a "Hello World" message, making it perfect for understanding Docker concepts without the complexity of a full-featured application.

## 🏗️ Project Structure

```
ExampleDocker/
└── ExampleNode/
    ├── app.js              # Main Express application
    ├── Dockerfile          # Docker configuration file
    ├── package.json        # Node.js dependencies
    └── package-lock.json   # Locked dependency versions
```

## 🚀 The Application

The application is a minimal Express.js server with:

- A single route (`/`) that responds with "Hello World"
- Runs on port 4000
- Uses Express.js v5.1.0

## 🐳 Docker Configuration

The `Dockerfile` includes:

- **Base Image**: Node.js 22.6.0
- **Working Directory**: `/usr/src/app`
- **Exposed Port**: 4000
- **Startup Command**: `node app.js`

## 📋 Prerequisites

- [Docker](https://docs.docker.com/get-docker/) installed on your machine
- [Node.js](https://nodejs.org/) (optional, only needed for local development without Docker)

## 🔧 How to Run

### Option 1: Run with Docker (Recommended for Learning)

1. **Navigate to the ExampleNode directory:**

   ```bash
   cd ExampleNode
   ```

2. **Build the Docker image:**

   ```bash
   docker build -t example-node-app .
   ```

3. **Run the container:**

   ```bash
   docker run -p 4000:4000 example-node-app
   ```

4. **Access the application:**
   Open your browser and visit: `http://localhost:4000`

5. **Stop the container:**
   Press `Ctrl + C` or run:
   ```bash
   docker ps  # Get the container ID
   docker stop <container-id>
   ```

### Option 2: Run Locally (Without Docker)

1. **Navigate to the ExampleNode directory:**

   ```bash
   cd ExampleNode
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Start the application:**

   ```bash
   node app.js
   ```

4. **Access the application:**
   Open your browser and visit: `http://localhost:4000`

## 📚 Useful Docker Commands

Here are some helpful Docker commands for this project:

```bash
# Build an image
docker build -t example-node-app .

# Run a container
docker run -p 4000:4000 example-node-app

# Run container in detached mode (background)
docker run -d -p 4000:4000 example-node-app

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop a container
docker stop <container-id>

# Remove a container
docker rm <container-id>

# List images
docker images

# Remove an image
docker rmi example-node-app

# View container logs
docker logs <container-id>

# Execute commands in a running container
docker exec -it <container-id> /bin/bash
```

## 🎯 Learning Objectives

This project helps you understand:

- ✅ How to write a Dockerfile
- ✅ Building Docker images
- ✅ Running containers from images
- ✅ Port mapping between host and container
- ✅ Basic Docker CLI commands
- ✅ The difference between running an app locally vs. in a container

## 🔍 What's Happening Inside the Dockerfile?

```dockerfile
FROM node:22.6.0              # Use Node.js 22.6.0 as the base image
WORKDIR /usr/src/app          # Set the working directory in the container
COPY package*.json app.js ./  # Copy necessary files to the container
RUN npm install               # Install dependencies inside the container
EXPOSE 4000                   # Document that the container listens on port 4000
CMD ["node", "app.js"]        # Command to run when container starts
```

## 💡 Next Steps

To deepen your Docker knowledge, try:

- Adding environment variables using `ENV` in the Dockerfile
- Creating a `.dockerignore` file to exclude unnecessary files
- Using Docker Compose for multi-container applications
- Implementing volume mounting for development
- Optimizing the Dockerfile with multi-stage builds
- Exploring Docker networking between containers

## 📄 License

This is a learning project created for educational purposes.

---

**Happy Dockering! 🐳**
