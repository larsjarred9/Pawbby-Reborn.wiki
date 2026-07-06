Here is the fully updated markdown for your Wiki! I've inserted the new Step 3 and shifted the rest down:

# 🚀 PM2 Deployment (Recommended)

Because Pawbby Reborn needs to constantly listen to your local Wi-Fi to track exactly when your cat visits the litter box, **it needs to stay awake 24/7**. 

If you run the app normally, it will shut down the second you close the window. To solve this, we use **PM2**—a simple tool that keeps your dashboard running invisibly in the background forever, even if your computer restarts!

### 📋 Prerequisites
Before you begin, ensure your system has the following installed:
- 🟢 **Node.js** (v18 or higher)
- 📦 **npm** (Node Package Manager)
- 🖥️ **Git** (for cloning the repository)

---

### 🛠️ Step-by-Step Installation

**1. Clone the repository**  
First, grab the latest code from GitHub and navigate into the `web` directory:
```bash
git clone https://github.com/larsjarred9/Pawbby-Reborn.git
cd Pawbby-Reborn/web
```

**2. Install dependencies**  
Install all required Node.js packages:
```bash
npm install
```

**3. Run the Setup Wizard**  
Initialize your database and generate your configuration file using our interactive setup wizard:
```bash
npm run setup
```

**4. Install PM2 globally**  
Since PM2 is a system-wide tool, you'll need to install it globally using `sudo`:
```bash
sudo npm install -g pm2
```

**5. Build the production application**  
Compile the Nuxt 4 frontend into an optimized, lightning-fast production bundle:
```bash
npm run build
```

**6. Start the application in the background**  
Move back to the root folder and tell PM2 to start the application using our pre-configured ecosystem file:
```bash
cd ..
pm2 start ecosystem.config.cjs --env production
```

**7. Enable auto-start on reboot**  
Tell PM2 to automatically wake up and start Pawbby Reborn whenever your device restarts:
```bash
pm2 save
pm2 startup
```
*(Note: `pm2 startup` might output a custom command for you to copy-paste and run depending on your Linux distribution. Follow any instructions it prints!)*

**8. Access the Dashboard**  
Open a web browser and navigate to `http://localhost:3333`. 
*(If you are accessing the dashboard from a different computer or phone, replace `localhost` with the IP address of the device running Pawbby Reborn, e.g., `http://192.168.1.50:3333`).*

---

### ✨ Updating (1-Click Auto Update)

The best part about using PM2? **You never need to touch the terminal again!** 

When a new version of Pawbby Reborn is released, a green banner will appear in your dashboard UI. Simply click **"Confirm & Update"**, and the auto-updater will seamlessly pull the latest code, rebuild the app, and restart the PM2 background service entirely on its own.