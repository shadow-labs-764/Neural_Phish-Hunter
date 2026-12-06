# Neural Phish-Hunter

![Version](https://img.shields.io/badge/version-v1.0.4-blue)
![Status](https://img.shields.io/badge/status-archived-lightgrey)
![License](https://img.shields.io/badge/license-ISC-green)

An AI-driven, privacy-first web application that analyzes URL lexical structures to detect zero-day phishing threats, secured via a zero-trust Tailscale mesh and Cloudflare Tunnel architecture.

> **Deployment Status:** The live `nexus-lab.tech` cloud node has been decommissioned following project completion. The repository is maintained in an archived state and is fully operational in air-gapped localhost mode.

<<<<<<< HEAD
## 🌐 Live Demo

try out the neural-phish_hunter application using this demo link: **[nexus-lab.tech](https://nexus-lab.tech)**

## ✨ Key Features
* **AI Lexical Analysis:** Utilizes a custom TF-IDF vectorizer and Logistic Regression model (Scikit-Learn) to score URLs instantly.
* **Zero-Friction Public Interface:** A clean, "Public Trust" aesthetic for everyday users to scan URLs anonymously.
* **Dual-Theme Architecture:** Client-side CSS variable toggle to switch between Public Trust and a high-contrast "Technocrat" aesthetic.
* **Hidden Command Portal:** A clandestine, multi-tap developer portal granting access to historical scan logs via secure session cookies.
* **Zero-Trust Infrastructure:** The MySQL database is completely isolated on a secondary Azure node, accessible only to the Node.js backend via an encrypted WireGuard (Tailscale) mesh.
=======
---
>>>>>>> 8eab39d (Release v1.0.4: Stabilize auth/telemetry, sync dependencies, finalize docs)

## Architecture

<<<<<<< HEAD
## 🏗️ Architecture Overview
This system operates on a multi-node distributed architecture:
1. **Node 1 (API \u0026 ML Edge):** Hosts the Express API and the headless Python inference script. Routes incoming client requests, spawns the ML process, and returns the JSON autopsy.
2. **Node 2 (The Vault):** A heavily restricted database instance stripped of its public IP. Only accepts port 3306 traffic originating from Node 1's specific `100.x.x.x` Tailscale IP.

## 🚀 Development \u0026 Setup
=======
Neural Phish-Hunter uses a decoupled "Inside-Out" zero-trust architecture. External traffic terminates at Cloudflare's edge and routes through an encrypted tunnel to Nginx, while database telemetry travels exclusively over a private Tailscale WireGuard mesh.

```text
[Client] ──(HTTPS)──> [Cloudflare Tunnel] ──> [Nginx Reverse Proxy]
                                                      │
                                              (127.0.0.1:3000)
                                                      ▼
                                            [Node.js / Express API]
                                              ├──> [Python AI Engine (scikit-learn)]
                                              └──(Tailscale Mesh)──> [MySQL: zero_trust_vault]
```
>>>>>>> 8eab39d (Release v1.0.4: Stabilize auth/telemetry, sync dependencies, finalize docs)

## Key Features

* **Lexical Threat Analysis:** Uses a custom tokenizer (`make_tokens`) paired with a TF-IDF Vectorizer and Logistic Regression classifier (`90.85%` validation accuracy) to score URLs without pinging external domains.
* **Public Surface UI:** Glassmorphism interface featuring Light/Dark modes, real-time threat autopsy, anomaly token breakdown, one-click URL defanging, and dossier export.
* **Ghost DOM & Operative C2:** Hidden administrative interface unlocked via a server-validated passphrase and backed by `bcrypt`-hashed operative credentials in MySQL.
* **Live Telemetry Stream:** High-contrast terminal dashboard with real-time AJAX polling (`2s` interval) for monitoring incoming scan verdicts.
* **Air-Gapped Resilience:** Capable of running entirely on `127.0.0.1` with local MySQL and Python inference when external connectivity is unavailable.

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & API** | Node.js, Express 5, `mysql2`, `bcrypt` |
| **AI / ML Engine** | Python 3.12, `scikit-learn` (1.9.1), `joblib`, `numpy`, `scipy` |
| **Database** | MySQL / MariaDB (`zero_trust_vault`) |
| **Infrastructure** | Nginx, PM2, Cloudflare Zero Trust Tunnel, Tailscale WireGuard |
| **Frontend** | Vanilla JS, HTML5, CSS3 (Glassmorphism + Terminal C2 overrides) |

## Local / Air-Gapped Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/shadow-labs-764/Neural_Phish-Hunter.git
   cd Neural_Phish-Hunter
   ```

2. **Install Node.js dependencies**

   ```bash
   npm install
   ```

3. **Set up the Python AI Engine**

   ```bash
   cd ai_engine
   python3 -m venv venv
   source venv/bin/activate
   pip install -r ../requirements.txt
   cd ..
   ```

<<<<<<< HEAD
## 🎓 Academic Context
This project was developed as a Minor Project Submission for B.Tech CSE (Cybersecurity), focusing on secure web development, cross-process API orchestration, and zero-trust cloud deployment.
=======
4. **Configure Environment Variables**

   Create a `.env` file in the root directory:

   ```env
   PORT=3000
   TAILSCALE_DB_IP=127.0.0.1
   DB_USER=your_db_user
   DB_PASSWORD=your_db_password
   DB_NAME=zero_trust_vault
   OPERATIVE_PASSPHRASE=your_ghost_dom_passphrase
   ```

5. **Import the Database & Launch**

   ```bash
   mysql -u root -p -e "CREATE DATABASE zero_trust_vault;"
   mysql -u root -p zero_trust_vault < zero_trust_vault.sql
   node server.js
   ```

   Access the interface at `http://localhost:3000`.

---

## Future Plans (v2.0 Roadmap)

* **Full Containerization:** Package the Express bridge, Python AI engine, and MySQL vault into a `docker-compose.yml` stack to eliminate cross-platform dependency drift (`scikit-learn` / `bcrypt` version mismatches).
* **Hybrid Feature Extraction:** Augment lexical tokenization with live host-based signals (WHOIS domain age, TLS certificate issuer, DNS TTL) and upgrade the classifier to **XGBoost** or **LightGBM** to reduce false positives on complex URLs.
* **Browser Extension:** Expose the inference engine as a persistent FastAPI microservice paired with a lightweight browser extension that scores links on hover before navigation.
* **Automated Retraining Pipeline:** Feed verified Operative C2 feedback back into the training dataset for periodic model weight updates.
>>>>>>> 8eab39d (Release v1.0.4: Stabilize auth/telemetry, sync dependencies, finalize docs)
