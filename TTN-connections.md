# Tutorials
## Add RAK Gateway (RAK7268V2) to TTN
**Gateway Side:**

1. **Plug in the Gateway**  
   - The Gateway will create a WiFi hotspot named "RAKxxxxx."
   - Connect to this WiFi network and open a browser at [192.168.230.1](http://192.168.230.1).

2. **Initial Setup**  
   - Set a root password.
   - Select your country and frequency band.

3. **Connect Gateway to Local Network**  
   - Click on the third icon on the left sidebar (Network).
   - Add the Gateway to your WiFi (if you haven't used RJ45).
   - Reconnect to the Gateway through your WiFi (Get new IP address from access point).

4. **Find Gateway EUI**  
   - Click on the first icon in the left menu (Dashboard) and go to "Overview" to find the Gateway EUI.

---

**TTN (The Things Network) Side:**

1. **Create a TTN Account**  
   - Open the [TTN Console](https://console.thethingsnetwork.org/) and log in.
   - Choose the "Europe" region (or your specific region if applicable).

2. **Register the Gateway**  
   - Go to **Gateway > Register Gateway**.
   - Copy the Gateway EUI from the previous step and paste it into TTN.
   - Choose a unique Gateway ID.
   - Select the same frequency plan as your Gateway.
   - Enable "Require Authentication Connection."
   - Click **Register Gateway**.

---

**Gateway Side:**

1. **Configure Basic Station Mode**  
   - Click the second icon (Configuration).
   - Select **Basic Station** mode.
   - Choose **LNS Server** and add the TTN server URL in the format `wss://<server-url>` (e.g., `wss://au1.cloud.thethings.network`). You can find the URL in TTN Console under your Gateway Setting)
   - Set port to **8887**.
   - Select **TLS Server & Client Token Authentication**.

2. **Add Authentication Certificate**  
   - Download the certificate from [Let’s Encrypt](https://letsencrypt.org/certs/isrgrootx1.pem) and upload it to the Gateway.

3. **Configure API Key in TTN**  
   - Go to **API-keys** in TTN, then **Add API Key**.
   - Grant specific rights and choose “Link as Gateway to Gateway server for traffic…”
   - Generate the key, copy it, and add it to the Gateway settings.
   - Save changes.

---

**Final Verification**

- Back in TTN, verify that the Gateway has established a connection. You should see it as connected in the TTN Console.

---

## Add ELOC to TTN

   - Open [TTN](https://console.cloud.thethings.network/) and select your region
   - Click **Add End Device** and select the correct application for it

   **End device type**
   - Choose "Enter device specifics manually"
   - Frequency plan for Indo: **Asia 920-923 Group 2** with only default channels and dwell time disabled
   - LoRaWAN Specification: **1.1.0**
   - RP002 Regional Parameters: **1.0.4**

   **Provisioning information**
   - **JoinEUI**: All zeros
   - **DevEUI**: From ELOC-Serial-Data-Sheet
   - **AppKey**: From ELOC-Serial-Data-Sheet
   - **NwkKey**: From ELOC-Serial-Data-Sheet
   - **End device ID**: `eloc-00123` *(TTN does not support underscore)*

Click "**Register End Device**" and done.

**The frequency plan on the ELOC device must align with the selected frequency range on the TTN side** and can be adjusted using the [ELOC app](https://play.google.com/store/apps/details?id=de.eloc.eloc_control_panel_2&hl) under `Settings-LoRaWAN-Region`. In our case for Indonesia: "AS923_2"

---
## Troubleshooting
**1. Dev Nonces too small**
 - Select the Device in TTN
 - Click **Settings**
 - Expand **Join Settings**
 - **Reset Used DevNonces**
 - To prevent it happening enable **Reset join nonces**
