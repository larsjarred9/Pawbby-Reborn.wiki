# 🛠️ NPM Setup (Development)

This deployment method is perfect for testing, tinkering, viewing the dashboard quickly, or actively developing new features for the project. 

Because the dashboard runs directly in your active terminal, **it will shut down as soon as you close your window**. For this reason, it is *not* suitable for 24/7 background usage if you want the dashboard to constantly intercept litter box events while you're away.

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
Install all required Node.js packages for the frontend and backend:
```bash
npm install
```

**3. Run the interactive setup wizard**  
This built-in wizard will guide you through connecting your Pawbby litter box securely in under 5 minutes, generating your encryption keys, and finding your local IPs without needing to manually modify configuration files.
```bash
npm run setup
```

**4. Start the development server**  
Boot up the Nuxt 4 development environment:
```bash
npm run dev
```

**5. Access the Dashboard**  
Open a web browser and navigate to `http://localhost:3333`. 
The development server supports **Hot Module Replacement (HMR)**, so any code changes you make to Vue files or API routes will instantly reflect in the browser without needing a refresh!

---

### 🔄 Updating

You can technically use the built-in 1-Click Update button from the UI to update the codebase, and HMR will try to reload the changes. 

However, because you are running a simple terminal command, the update script cannot forcefully restart the dev server on its own if things get stuck (especially if dependencies change). 

For the most reliable update experience in a dev environment:
1. Press `Ctrl+C` in your terminal to stop the server.
2. Run `git pull origin main` to fetch the latest code.
3. Run `npm install` just in case dependencies changed.
4. Run `npm run dev` again to boot it back up!