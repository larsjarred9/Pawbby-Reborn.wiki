##🏠 Home Assistant Add‐on

This deployment method is an easy way to run Pawbby Reborn for seamless 24/7 background operation. 
It integrates directly into Home Assistant OS / Supervised, boots automatically with your system, monitors litter box events continuously, and allows you to access the dashboard directly from your Home Assistant sidebar via Ingress.

### 📋 Prerequisites

Before you begin, ensure you have:
* 🟢 **Home Assistant OS** or a **Home Assistant Supervised** installation
* 📦 Access to the **Add-on Store** with administrator permissions
* 🌐 Your Pawbby litter box connected to the same local network

---

### 🛠️ Step-by-Step Installation

#### 1. Add the custom repository
In your Home Assistant instance, navigate to **Settings** -> **Add-ons** -> **Add-on Store**.
Click the **three dots (⋮)** in the top-right corner, select **Repositories**, paste the following URL, and click **Add**:

```text
[https://github.com/larsjarred9/Pawbby-Reborn-HA](https://github.com/larsjarred9/Pawbby-Reborn-HA)
```

#### 2. Install the Add-on
Close the repository modal and refresh your browser page. Scroll down to find the newly added repository (or search for **Pawbby Reborn**), click on the add-on card, and select **Install**.

#### 3. Configure startup options
Once the installation finishes, toggle the following settings according to your preference:
* **Start on boot:** (ensures 24/7 background intercepting)
* **Watchdog:** (automatically restarts the add-on if it stops unexpectedly)
* **Show in sidebar:** (provides quick 1-click access from Home Assistant)

#### 4. Start the Add-on
Click **Start**.

#### 5. Complete the setup wizard & access the dashboard
Click **Open Web UI** (or select **Pawbby Reborn** from your left sidebar). Follow the on-screen interactive setup wizard to link your device, set up encryption keys, and complete configuration without touching manual config files.

---

### 🔄 Updating

Updating through Home Assistant is entirely managed via the native supervisor dashboard:

1. Navigate to **Settings** -> **Add-ons**.
2. When a new version is released, an **Update** button will automatically appear on the **Pawbby Reborn** add-on card.
3. Click **Update** (and optionally check *Create backup before update* for peace of mind).
4. The supervisor will pull the latest container image and restart the service automatically without losing your configuration.