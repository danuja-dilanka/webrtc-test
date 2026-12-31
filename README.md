# WebRTC WSS / SIP Auth & Call Status Debugger

A lightweight, single-file, browser-based diagnostic tool built with [JsSIP](https://jssip.net/) for testing and troubleshooting WebRTC over WebSockets (WSS), SIP authentication, registration, ICE/DTLS connectivity, and live RTP audio calls.

No build step, backend, or installation required—just open `index.html` in your browser.

---

## ✨ Features

* **Raw WSS Handshake Probe:** Isolates TLS certificate, port, proxy (`Upgrade` headers), and `sip` subprotocol issues by opening a raw WebSocket connection *before* initializing SIP.
* **Microphone Permission Test:** Quickly verifies browser `getUserMedia` access and identifies the active audio input device.
* **SIP Auth & Registration Diagnostics:** Connects to any SIP-over-WSS server (Asterisk, FreeSWITCH, Kamailio, OpenSIPS, etc.) and parses registration failures with human-readable hints.
* **Built-in SIP Error Explainer:** Automatically translates common SIP error codes (`401`, `403`, `404`, `408`, `480`, `486`, `488`, `500`, `503`) into actionable troubleshooting tips.
* **Live State Badges:** Real-time visual indicators for **WSS Transport**, **SIP Auth / Registration**, **Call State**, and **ICE / DTLS State**.
* **Call Controls & RTP Stats:** Make outbound calls, answer incoming calls, and monitor live inbound/outbound RTP packet counts, packet loss, and jitter every 5 seconds.
* **Real-Time Trace Logs:** Color-coded logs with optional raw SIP frame capture, plus one-click **Copy**, **Export `.txt`**, and **Clear** actions.

---

## 🚀 Quick Start

1. **Download or clone** this repository.
2. **Open `index.html`** directly in a modern browser (Chrome, Edge, Firefox).
   > **Tip:** For microphone access (`getUserMedia`) to work properly on all browsers, serve it via `localhost` or `https://` rather than `file://` if needed.
   ```bash
   # Optional: serve locally using Python
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

---

## 🛠️ How to Use

### 1. Pre-Flight Checks
* **Raw WSS Handshake Test:** Enter your WSS URL (e.g., `wss://pbx.example.com:8089/ws`) and click **Raw WSS Handshake Test**. This confirms your SSL certificate, port, and WebSocket proxy are working.
* **Test Mic Permissions:** Click **Test Mic Permissions** to ensure your browser allows audio access.

### 2. SIP Registration
Fill in the configuration fields:
| Field | Description | Example |
| :--- | :--- | :--- |
| **WSS Server URL** | Secure WebSocket endpoint of your PBX | `wss://pbx.example.com:8089/ws` |
| **SIP URI** | Full SIP Address of Record (AOR) | `sip:1001@pbx.example.com` |
| **Auth Username** | Optional; leave blank if same as URI user | `1001` |
| **SIP Password** | Extension secret / password | `••••••••` |
| **STUN / TURN Server** | Comma-separated ICE server URLs | `stun:stun.l.google.com:19302` |

Click **Connect & Register** and watch the **WSS Transport** and **SIP Auth / Reg** badges update.

### 3. Test Calls & Media
* Enter a destination extension or full SIP URI (e.g., `1002` or `sip:1002@domain`).
* Click **Dial** to place a test call, or wait for an incoming call and click **Answer**.
* Monitor the **ICE / DTLS State** badge and the log panel for candidate gathering and periodic RTP audio statistics.

---

## 🔍 Common SIP Error Hints

| Code | Meaning | Likely Cause |
| :--- | :--- | :--- |
| **401** | Unauthorized | Wrong password, `authorization_user`, or auth realm. |
| **403** | Forbidden | Invalid credentials, IP blocked by ACL, or WebRTC transport disabled. |
| **404** | Not Found | Extension does not exist or missing dialplan context. |
| **408** | Request Timeout | Firewall/NAT dropping packets or server unresponsive. |
| **480** | Temporarily Unavailable | Target extension is offline/unregistered or on DND. |
| **486** | Busy Here | Callee rejected the call or line is busy. |
| **488** | Not Acceptable Here | Codec mismatch or SDP/DTLS/SRTP (`AVPF`) misconfiguration. |
| **500** | Server Internal Error | PBX dialplan or backend script error. |
| **503** | Service Unavailable | Trunk down, max channels reached, or SIP service overloaded. |

---

## 📦 Dependencies

* [JsSIP `3.10.0`](https://cdn.jsdelivr.net/npm/jssip@3.10.0/dist/jssip.min.js) (loaded via jsDelivr CDN).

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
