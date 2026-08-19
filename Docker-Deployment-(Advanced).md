# 🐳 Docker Quickstart (GHCR)

We officially host multi-architecture Docker images on the GitHub Container Registry (GHCR)! You no longer need to clone the repository or build the code locally to run Docker.

### 📋 Prerequisites

Before you begin, ensure your machine has the following installed:
* 🐳 **Docker Engine** (or Docker Desktop)
* 🐙 **Docker Compose** (optional, if using compose)

---

### 🛠️ Installation Options

You can deploy Pawbby Reborn using either Docker Compose (recommended for easier management) or a standard single-line command.

#### Option A: Docker Compose (Recommended)

Create a `docker-compose.yml` file anywhere on your server and paste the following:

```yaml
services:
  pawbby-reborn:
    image: ghcr.io/larsjarred9/pawbby-reborn:latest
    container_name: pawbby-reborn
    ports:
      - "3333:3333"
    volumes:
      - pawbby_data:/app/data
    restart: unless-stopped

volumes:
  pawbby_data:
```

Then, start the container in the background by running:
```bash
docker compose up -d
```

#### Option B: Docker Run (One-Liner)

If you prefer a one-liner without creating a compose file, simply execute:
```bash
docker run -d \
  --name pawbby-reborn \
  -p 3333:3333 \
  -v pawbby_data:/app/data \
  --restart unless-stopped \
  ghcr.io/larsjarred9/pawbby-reborn:latest
```

---

### 🌐 Accessing the Dashboard

Open your browser and navigate to:
```text
http://localhost:3333
```
*(If accessing from another machine on your local network, replace `localhost` with your host server's local IP address, e.g., `http://192.168.1.50:3333`).*

---

### 💡 Helpful Docker Tips

* 📝 **Viewing Logs:** Monitor real-time litter box events and traffic with:
  ```bash
  # If using Docker Compose:
  docker compose logs -f

  # If using Docker Run:
  docker logs -f pawbby-reborn
  ```
* 💾 **Data Persistence:** The named volume `pawbby_data` persists the database and encryption keys across container updates and restarts.
* 🔌 **Changing Ports:** If port `3333` is already in use on your host, adjust the host port mapping (e.g., `-p 8080:3333` or `ports: - "8080:3333"`).

---

### 🔄 Updating

When a new version is released, updating is as simple as pulling the latest image and restarting your container.

#### If using Docker Compose:
Run the following commands in the directory containing your `docker-compose.yml` file:
```bash
docker compose pull
docker compose up -d
```
Running `docker compose up -d` automatically detects the newly pulled image and recreates the container without data loss.

#### If using Docker Run:
```bash
docker pull ghcr.io/larsjarred9/pawbby-reborn:latest
docker stop pawbby-reborn
docker rm pawbby-reborn
```
Then simply rerun the `docker run` command from Option B.