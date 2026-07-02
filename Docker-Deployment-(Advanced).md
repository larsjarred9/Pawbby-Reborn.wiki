# 🐳 Docker Deployment (Advanced)

> [!WARNING]
> **Advanced Tool Warning:** Docker is an advanced deployment tool. We highly recommend having prior knowledge of Docker and containerization before choosing this route. Because host machines, network configurations, and firewall rules vary wildly across different environments (Synology, TrueNAS, Ubuntu, etc.), we can only provide **minimal setup support** for Docker deployments.

Docker is the cleanest and most robust way to run Pawbby Reborn. It packages all dependencies, databases, and runtimes into a single isolated container, ensuring it won't conflict with anything else running on your machine.

This is the highly recommended deployment method for home servers such as **Synology NAS, Unraid**, or dedicated Linux machines.

### 📋 Prerequisites
Before you begin, ensure your system has the following installed:
- 🐳 **Docker** 
- 🐙 **Docker Compose**
- 🖥️ **Git** (for cloning the repository)

---

### 🛠️ Step-by-Step Installation

**1. Clone the repository**  
First, grab the code from GitHub and navigate into the main project folder:
```bash
git clone https://github.com/larsjarred9/Pawbby-Reborn.git
cd Pawbby-Reborn
```

**2. Build and start the container**  
Tell Docker to pull the required OS images, build our container from scratch, and start it persistently in the background (`-d` flag):
```bash
docker compose up --build -d
```
*(Note: The very first time you run this, it may take a minute or two to download everything and compile the application).*

**3. Access the Dashboard**  
Open a web browser and navigate to `http://localhost:3333`. 
*(If you are accessing the dashboard from a different computer or phone, replace `localhost` with the IP address of the device running Pawbby Reborn, e.g., `http://192.168.1.50:3333`).*

---

### 💡 Helpful Docker Tips

- 📝 **Viewing Logs:** You can view real-time logs to monitor your litter box activity or troubleshoot by running:
  ```bash
  docker compose logs -f
  ```
- 💾 **Database Persistence:** The included `docker-compose.yml` file automatically maps a local `data/` folder on your host machine to `/app/data` inside the container. This ensures your `pawbby.db` database is permanently and safely saved, even if you delete, restart, or rebuild the container!
- 🔌 **Port Conflicts:** If port `3333` is already taken by another app on your server, simply open `docker-compose.yml` and change `ports: - "3333:3333"` to something like `ports: - "8080:3333"` (where `8080` is your desired port). Then, rerun `docker compose up -d` to apply the change.
- 🛑 **Starting / Shutting Down:** To stop the background service, run `docker compose down`. To start it back up again later, simply run `docker compose up -d`.

---

### 🔄 Updating (Manual Rebuild)

Because Docker containers use pre-built, strictly isolated images, the in-app "1-Click Update" system is deliberately disabled. Running raw `git pull` commands inside a running container violates Docker's core philosophy.

To safely and cleanly update to the newest version, you must pull the latest code and rebuild the image yourself:

```bash
git pull origin main
docker compose up --build -d
```
*(Don't worry, your database is safely mounted outside the container, so you will never lose any data during a rebuild!)*