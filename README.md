# Dockerized 2048 Game

Containerized 2048 web game built on `ubuntu:22.04` and served via Nginx.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)

## Quick Start

1. **Build the Docker image**

   ```bash
   docker build -t 2048-game .
   ```

2. **Run the container**

   ```bash
   docker run -d -p 80:80 2048-game
   ```

3. Open `http://localhost` in your browser to play.

## Author

- [Pratham Nagpure](https://github.com/tagging-danger/)

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
