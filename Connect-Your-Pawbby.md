# 🔌 Connect Your Pawbby
## 📖 Overview

To communicate directly with your Pawbby devices, Pawbby Reborn needs each device's: 
- **Device ID** (also called **Virtual ID**)
- **Local Key**

These credentials are stored on your device but are not exposed by Pawbby's software. We'll use the Tuya IoT Platform once to retrieve them.

This is a one-time setup. Once completed, Pawbby Reborn communicates directly with your devices over your local network and no longer relies on the Pawbby cloud.

### 🎯 What we'll do

1. 📱 [Connect your Pawbby devices to Smart Life](#-step-1-connect-your-devices-to-the-smart-life-app)
2. ☁️ [Create a Tuya Cloud Project](#-step-2-create-a-cloud-project-on-the-tuya-developer-platform)
3. 🔗 [Link Smart Life to your Cloud Project](#-step-3-connect-tuya-smart-life-to-cloud-project)
4. 🔑 [Retrieve your Device ID and Local Key](#-step-4-retrieve-your-device-id-and-local-key)
5. ⚙️ [Enter your credentials into Pawbby Reborn](#️-step-5-enter-your-device-id-and-local-key-in-pawbby-reborn)

### 📋 Prerequisites
Before you begin, ensure your system has the following installed:
- 🟢 **Node.js** (includes `npm`, which we'll use to install the Tuya CLI)
- 📦 **npm** (Node Package Manager)

---

## 🛠️ Step-by-Step Installation
### 📱 Step 1: Connect your devices to the Smart Life app

**1A)** Acquire the SmartLife app from Tuya to your smartphone. There are multiple Tuya apps, so ensure you download the correct one:
- [Android](https://play.google.com/store/apps/details?id=com.tuya.smartlife&hl=da)
- [iOS](https://apps.apple.com/dk/app/smartlife-smart-living/id1115101477?l=da)

You might need to make an account to use the app. Once the Dashboard is visible to you, continue to **1B**

**1B)** Make your Pawbby Litter Box ready to pair with the app.
- On the physical display of your Pawbby, iterate until you find "Connect to Wi-fi"
- Press "✓" on the Display, and the Wi-fi 🛜 icon should start animating on your box
- Proceed to **1C** 

**1C)** Press "Add Device" and wait for your Pawbby to show up.

<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/0b2c5bb0-bacc-4abc-b87b-e3c9b8382f56" />
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/81b95960-bed6-452f-a85d-32ed446d22ff" />

Once your Pawbby has shown up, you can then add it. <br/>

> 💡 **Tip**
>
> This process can take a few minutes. If one of your cats decides it's the perfect time to use the litter box, pairing may fail. Simply try again—it should eventually succeed.

**1D)** You have now finished Step 1! 🎉

Now that your devices are connected to a Tuya app, we need to connect it to a development project to retrieve the necessary data.

---

### ☁️ Step 2: Create a Cloud Project on the Tuya Developer Platform

**2A)** Start by opening https://auth.tuya.com/

<img width="900" height="500" alt="image" src="https://github.com/user-attachments/assets/37ba3770-d4e4-4a61-a2d8-08640ad6c210" />

**2B)** Create a developer account, you will connect this account to your Tuya App setup from Step 1, so it might be a good idea to have matching email and country.

**2C)** You should now be presented with the Developer dashboard. From here we create a new Cloud Project.

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/85ebe715-173a-4172-a9f8-e334e1ff14fa" />

In the sidebar choose Cloud -> Project Management -> Create Cloud Project

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/3dcd4d3b-f2d5-4f9a-8cc5-4cf992efa658" />

- Project name: Whatever you feel like
- Description: skip 
- Industry: Select **Smart Home**
- Development Method: Select **Smart Home**
- Data Center: Choose the one closest to you, it is important that this aligns with your Tuya Smart Life app on your device. Otherwise you won't be able to connect.

**2D)** Authorize Services for your Cloud Project

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a28632c0-9a88-454b-9548-743b8ebed047" />

These should be selected per default, but just in case they should be:
- IoT Core
- Authorization Token Management 
- Data Dashboard Service
- Smart Home Basic Service
- [Deprecated]Smart Home Scene Linkage

**2E)** You have now finished Step 2! 🎉 Now we will connect the dots.

---

### 🔗 Step 3: Connect Tuya Smart Life to Cloud Project

**3A)** Inside your Cloud Project select "Devices"

> If you receive an error here and can't enter, you might have applied the wrong data center to your project

<img width="1000" height="400" alt="image" src="https://github.com/user-attachments/assets/82d19114-8b23-46f2-b8fc-451237fa87b5" />

**3B)** Press "Add App Account" and scan the QR with your **Tuya SmartLife app**.

<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/eb368a89-8fab-4fd3-94ff-fd58ef4ca2fe" />
<img width="569" height="449" alt="image" src="https://github.com/user-attachments/assets/85696981-9eca-4ae9-b140-d4070dda4476" />


**3C)** Switch to the tab "All Devices" and confirm that your SmartLife app is now connected to your Tuya Cloud Project.

<img width="925" height="464" alt="image" src="https://github.com/user-attachments/assets/63b98feb-f5d6-4f38-af81-7e6e1d5dcd53" />

**3D)** You have now finished Step 3! 🎉 This was the hard part. Now we can get the data we need!

---

### 🔑 Step 4: Retrieve your Device ID and Local Key

**4A)** Install the Tuya CLI with Node:

```bash
npm install -g @tuyapi/cli
```

**4B)** Start the tuya-cli wizard:

```bash
tuya-cli wizard
```
**4C)**
The Wizard will ask you for API credentials. What is meant here is the Access/Client ID and Access Secret/Client Secret. These can be found in the overview of your Cloud Project:

<img width="988" height="641" alt="image" src="https://github.com/user-attachments/assets/455e99b0-8347-4c61-9ae7-c7c8b2fce32e" />

It will then ask for a Virtual ID of any of your devices. It doesn't matter which you choose, as long as it is connected to the Tuya SmartLife app, it doesn't even have to be your Pawbby. It will commonly look like: 'bf********************'

You can go back to the Tuya Developer Platform and select your Devices in the cloud project to see all connected, and just pick any.

**4D)** You can now see the **DeviceID** and **local Key** for all your connected devices! 

<img width="647" height="207" alt="image" src="https://github.com/user-attachments/assets/d1e246d8-c9af-46d7-b688-e9b52d6539d9" />

---

### ⚙️ Step 5: Enter your Device ID and Local Key in Pawbby Reborn

... TODO

---

<details>
<summary><strong>Final Result</strong></summary>

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/9b718780-b95c-40c3-9b10-29cd5da71f01" />


- All of your Pawbby devices appear as **Online** in Pawbby Reborn.
- You can control your litter boxes directly from Pawbby Reborn.
- The Tuya Cloud Project is no longer required for normal use.

</details>


> 💡 **Tip**
>
> You can now delete the app and your Tuya Development account. These are no longer needed, now that you have your **Local Key**. 
It might be a good idea to store your Local Key and Device IDs in a password manager, in case you ever have to reset your Pawbby Reborn.

> ⚠️ **Warning**
>
> Resetting or re-pairing your Pawbby (for example by reconnecting it to Wi-Fi or performing a factory reset) generates a **new Local Key**.
>
> If this happens, the **Local Key** stored in Pawbby Reborn will no longer work, and you'll need to repeat **Step 4B** to retrieve the new credentials.
>
> We recommend storing your **Device ID** and **Local Key** in a password manager so you always have them available. Just keep in mind that the **Local Key is only valid until the device is reset or re-paired.**