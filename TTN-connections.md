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

## Schedule a Nightly Gateway Reboot

A periodic reboot keeps the gateway and its LoRa packet forwarder healthy on long unattended deployments. WisGateOS 2 (the RAK7268V2/CV2 OS) has **no scheduled-reboot button in the web UI**, so we set it up with a one-line cron job over SSH. The example below reboots every night at **04:00** local gateway time.

> ⚠️ A reboot drops LoRa traffic for ~1–2 minutes while the gateway restarts. Unconfirmed uplinks sent during that window are lost, so pick a quiet hour.

**1. SSH into the gateway**

WisGateOS 2 has SSH (Dropbear) listening on the LAN by default — there is no on/off toggle to find in the UI. Just connect:

```sh
ssh root@<gateway-ip>
```

- **User:** `root`
- **Password:** the same login password you set for the web UI on first boot (there is no factory default).

**2. Add the cron job**

```sh
crontab -e
```

This opens the **vi** editor. Add this line (minute 0, hour 4, every day):

```
0 4 * * * /sbin/reboot
```

**How to save and exit vi:**
1. Press `i` to enter insert mode, then type (or paste) the line.
2. Press `Esc` to leave insert mode.
3. Type `:wq` and press `Enter` to **w**rite and **q**uit.

(To quit *without* saving, press `Esc` then type `:q!` and `Enter`. Note: `crontab -r` is a different command that **removes the entire crontab** — don't use it to exit the editor.)

The crontab is stored in `/etc/crontabs/root` and **persists across reboots and firmware upgrades** (but not a factory reset).

**3. Enable and start the cron daemon**

On WisGateOS/OpenWRT the cron service is sometimes off by default. Enable it so it starts on boot, then start it now:

```sh
/etc/init.d/cron enable
/etc/init.d/cron start
```

If you edit the crontab again later, run `/etc/init.d/cron restart` so it re-reads the file.

**4. Verify**

```sh
crontab -l                 # should show the 0 4 * * * line
/etc/init.d/cron status    # should report running
logread | grep cron        # cron activity in the system log
```

To test without waiting until 4 AM, temporarily set the time a couple of minutes ahead (e.g. `15 14 * * * /sbin/reboot`), confirm the gateway reboots, then change it back to `0 4 * * *`.

> **Time zone:** cron uses the gateway's local clock. Check **Settings → Date & Time** (or run `date`) and make sure NTP is working, otherwise "4 AM" will drift over time.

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
 - Expand **Network Layer**
 - **Reset session and MAC state**
