# Firebase System · Lighting Master

A **master board** for a fleet of solar street lights. It sits above the customer dashboards and tells the admin team, on one page, whether everything is healthy:
- the dashboards;
- the MQTT broker and the gateways;
- the Raspberry Pi that runs them, and the VPS doorway;
- Google sign-in and backups.

Logins use **Google Firebase Authentication**. Everything else runs on a **Raspberry Pi at home**.

> **Status:** design and clickable mockup. Nothing in it is wired to real servers yet, and the mockup uses sample data only.

![How the master board fits together](docs/images/diagram_overview.svg)

## The idea in one minute

| Part | Job |
|---|---|
| **Google Firebase Authentication** | Logins only: "Sign in with Google" or email and password, password reset, protection against password guessing. No light data goes to Google. |
| **Raspberry Pi at home = the master** | Runs the customer dashboards, the MQTT broker (Mosquitto) and the database. **All data stays on the Pi.** Runs from an SSD, with a small UPS and a backup to a second disk. |
| **VPS = the doorway** | A small cloud server with a fixed public address. Gateways and browsers connect to it, and it passes the traffic through a WireGuard tunnel to the Pi. It stores nothing except a nightly backup copy. |
| **Customer dashboards** | Each customer keeps their own dashboard (Fleet A, Fleet B, ...), with their own lights, readings and lamp control. |
| **Master board** (this repo) | For the admin team only. It shows **health**, never customer data. |

Why a tunnel? The Pi **dials out** to the VPS. So you don't need to change the home router or have a fixed home IP. It works even when the internet provider shares one IP among many homes (CGNAT).

## What the master board sees

![The master board sees health, not customer data](docs/images/diagram_health.svg)

| Page | Shows |
|---|---|
| **Health** | One-glance tiles for the Pi, the MQTT broker, the VPS doorway, Google sign-in and the last backup. Below them: each dashboard's health and the MQTT traffic for the last 12 hours. |
| **Dashboards** | Each customer dashboard: running or not, response time, gateways connected, lights reporting, lights with alarms. **Restart** a dashboard. |
| **MQTT broker** | Each gateway login: which dashboard it belongs to, connected or not, last message, messages today. |
| **Servers** | The Pi (CPU, memory, disk, temperature, UPS), the VPS and tunnel, Google sign-in, backups. |
| **Events** | Gateways connecting and disconnecting, restarts, backups, failed sign-ins. |
| **Settings** | Google sign-in (Firebase) setup and test, explained below. |

It never shows customer names, light names, places, readings or lamp control: those stay inside each customer's dashboard.

![Health page](docs/images/screen_health.png)

## Turning on Google sign-in

![Turn on Google sign-in in 4 steps](docs/images/diagram_signin.svg)

1. In the **Firebase console**, open your project → ⚙ **Project settings** → **General** → **Your apps**. Add a web app if there is none.
2. Copy the whole `firebaseConfig` block.
3. On the master board, open **Settings**, paste the block and click **Fill in**. The API key, auth domain, project ID and app ID fill themselves.
4. Click **Test connection**. Then click **Save**.

The test asks Google itself and shows a ✓, ! or ✗ for each check:

| Check | If it fails |
|---|---|
| All four values filled in and the right shape | Copy them again from Project settings |
| Google accepts the API key | The key is wrong, deleted or restricted |
| The key belongs to the project you entered | The values come from two different projects |
| The board's address is an authorized domain | Firebase console → Authentication → Settings → Authorized domains → Add domain |
| Google sign-in is enabled | Firebase console → Authentication → Sign-in method → Google → Enable |

Each failure says how to fix it, and Google's own reply is there to open for support.

The Firebase **web API key is not a password**: it only names your project, so it is safe to paste. Sign-ins are checked with Google's public keys, so the board needs no secret key file.

![Settings page](docs/images/screen_settings.png)

## Try the mockup

1. Download this repo (**Code → Download ZIP**) and unzip it.
2. Double-click `mockup/index.html`. It opens in your browser, with no install and no server.
3. Click **Sign in with Google** (it is a pretend sign-in). The board opens on Health.

On the sign-in page you can also try the "forgot password" link and a customer account, which is refused because only master admins may open the board.

On **Settings**, paste your own `firebaseConfig` and click **Test connection**. Opened from your PC, the test really contacts Google. Sandboxed preview pages that block calls to Google say so instead of testing.

![Sign-in page](docs/images/screen_signin.png)

## Ways to reach the Pi from anywhere

| Way | How | Good | Watch out |
|---|---|---|---|
| **A. VPS doorway (recommended)** | The Pi opens a WireGuard tunnel to the VPS. The VPS forwards HTTPS (443) and MQTT/TLS to the Pi. | No router changes. Works behind CGNAT. Hides the home IP. | The VPS must stay up. |
| B. Router port forward | Forward 443 and 8883 on the home router to the Pi. A dynamic DNS name follows the home IP. | No VPS. | Needs a public home IP, and opens the home network to the internet. |
| C. Cloudflare Tunnel | The Pi connects out to Cloudflare. | Free and easy for **web pages**. | Gateways need plain MQTT over TLS, which the free plan does not carry. Needs a domain on Cloudflare. |

## Honest notes

- A Pi at home depends on the home **power and internet**. A UPS covers short power cuts. If the home line is down, the dashboards can't be reached. The gateways keep their data for a while and send it again when the line is back.
- Keep **two copies** of the data: one on the Pi's second disk, one off site (for example, the nightly copy on the VPS).
- A Raspberry Pi 4 or 5 with 4–8 GB and an SSD comfortably runs Mosquitto, the dashboards and a SQLite database for hundreds of lights.

## Roadmap

1. Set up the Pi: Raspberry Pi OS 64-bit on an SSD, plus a UPS.
2. Install Mosquitto with TLS and one login per gateway, each limited to its own topics (`pattern readwrite %u/#`).
3. Move the customer dashboards onto the Pi and connect them to Mosquitto.
4. Create the Firebase project and turn on Google sign-in. Master admins only for the master board.
5. Build the master board for real: health checks, restart, events, and the Settings test running on the Pi.
6. Set up the WireGuard tunnel Pi → VPS, forward 443 and MQTT/TLS, and add the nightly backup.
7. Test from outside the home: a phone on mobile data, and a gateway pointed at the VPS address.

## Repo contents

| Path | What |
|---|---|
| `mockup/index.html` | The clickable master board, in one file. Open it by double-clicking. |
| `docs/images/diagram_*.svg` | The cartoon diagrams in this README. |
| `docs/images/screen_*.png` | Screenshots of the mockup. |
