# 🌍 Accessing Pawbby Reborn Away From Home

Because Pawbby Reborn is a **100% local** dashboard, it normally only works when your phone or computer is connected to the same Wi-Fi network as your server. 

However, if you want to check on your cat's litter habits or trigger a manual clean while you are at work or on vacation, you have two options for accessing your dashboard remotely.

We do not offer community support on setting up a VPN tunnel / port forwarding.

---

## 🟢 Option 1: Tailscale (Highly Recommended & Safe)

[Tailscale](https://tailscale.com/) is a free, zero-config VPN that securely connects your devices together as if they were in the same room. It is by far the safest, easiest, and most reliable way to access Pawbby Reborn remotely.

### Why Tailscale?
- **Zero open ports:** Your home network remains completely invisible to hackers and malicious bots.
- **No router configuration:** It effortlessly bypasses complex firewall rules and Carrier-Grade NAT (CGNAT).
- **Free:** Completely free for personal home use.

### Setup Instructions:
1. **Install on your Server:** Install Tailscale on the machine hosting Pawbby Reborn (e.g., your Raspberry Pi, Linux server, or NAS). Run `sudo tailscale up` to connect it to your network.
2. **Install on your Phone:** Download the Tailscale app from the iOS App Store or Google Play Store.
3. **Log In:** Log into the exact same account on both devices.
4. **Access the Dashboard:** Open the Tailscale app on your phone to find the unique "Tailscale IP" assigned to your server (e.g., `100.x.x.x`). 
5. Open your mobile browser and navigate to `http://100.x.x.x:3333` (replacing the IP with your unique address). 

You can now instantly access Pawbby Reborn from anywhere in the world, completely securely!

---

## 🔴 Option 2: Port Forwarding (Advanced)

> [!CAUTION]
> **Extreme Security Warning:** Port forwarding exposes your local server directly to the public internet. Within minutes, automated bots will find your open port and actively attempt to exploit it. 
> 
> While Pawbby Reborn **v0.4.0+** includes a built-in authentication system to password-protect your dashboard, any zero-day vulnerabilities in the underlying web framework could potentially be exploited by bad actors to gain access to your home network. **Only proceed if you fully understand the risks.**

If you cannot use Tailscale and absolutely must use Port Forwarding, follow these general steps *(exact steps vary wildly depending on your specific router brand)*:

### Setup Instructions:
1. **Find your Server's Local IP:** Identify the static local IP address of the machine running Pawbby Reborn (e.g., `192.168.1.50`).
2. **Log into your Router:** Open your web browser while at home and navigate to your router's admin panel (usually `192.168.1.1` or `10.0.0.1`).
3. **Locate Port Forwarding:** Find the "Port Forwarding", "NAT", or "Virtual Servers" section in your router's advanced settings.
4. **Create a New Rule:**
   - **Internal IP Address:** Your server's local IP (`192.168.1.50`)
   - **Internal Port:** `3333` (or the port Pawbby Reborn is currently using)
   - **External Port:** Choose a random, non-standard high port for security-through-obscurity (e.g., `18421`) rather than exposing `3333` directly.
   - **Protocol:** TCP
5. **Access the Dashboard:** Find your home's public IP address (by Googling *"What is my IP"* while on your home Wi-Fi). When you are away from home, you can access your dashboard by navigating to `http://YOUR_PUBLIC_IP:18421`. 

*(Note: If your ISP uses Dynamic IPs, your public IP address will eventually change and break your connection. To fix this, you will also need to configure a free DDNS service, like DuckDNS, on your router).*