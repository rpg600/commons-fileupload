# Build
```
docker run --rm -v "$PWD":/app -w /app openjdk:8-jdk bash -c "apt-get update && apt-get install -y ant && ant jar"
```