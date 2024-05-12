# Docker Images
To build the Docker images, follow these steps:

1. **Navigate to the directory containing your Dockerfiles:**
   ```bash
   cd ./Personal Assistant
   ```

2. **Build the base, chat and image:**
   ```bash
   docker build -f Dockerfile.base -t ghcr.io/bearlike/meeseeks-base:latest .
   docker build -f Dockerfile.chat -t ghcr.io/bearlike/meeseeks-chat:latest .
   docker build -f Dockerfile.api -t ghcr.io/bearlike/meeseeks-api:latest .
   ```

```bash
# Run the chat application 
docker run --env-file docker-meeseeks.env -p 8502:8502 ghcr.io/bearlike/meeseeks-chat:latest 

# Run the API 
docker run --env-file docker-meeseeks.env -p 5123:5123 ghcr.io/bearlike/meeseeks-api:latest 
```