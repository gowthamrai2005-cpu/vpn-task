# 🧠 Cyber Security Internship – Task 8: Working with VPNs

## 🎯 Objective
Understand the role of Virtual Private Networks (VPNs) in protecting online privacy, securing communication, and masking IP addresses.

---

## 🧰 Tools Used
- **Operating System:** Ubuntu 24.04 LTS  
- **VPN Client:** ProtonVPN (Free Tier)  
- **Browser:** Firefox  
- **Verification Tool:** [https://whatismyipaddress.com](https://whatismyipaddress.com)

---

## 🪜 Steps Followed

### 1️⃣ Install ProtonVPN
```bash
sudo apt update
sudo apt install -y openvpn
sudo apt install -y protonvpn-cli
```

---

### 2️⃣ Login to ProtonVPN
Sign up at [https://protonvpn.com](https://protonvpn.com)  
Then login using:
```bash
protonvpn-cli login your_username
```

---

### 3️⃣ Connect to VPN
Connect to the fastest server:
```bash
protonvpn-cli connect --fastest
```

You can also view available servers:
```bash
protonvpn-cli list
```

---

### 4️⃣ Verify IP Address
Before connecting:
```bash
curl ifconfig.me
```
After connecting:
```bash
curl ifconfig.me
```

Alternatively, check on browser using [https://whatismyipaddress.com](https://whatismyipaddress.com)

✅ You should see a **different IP and location** when connected.

---

### 5️⃣ Check Encrypted Connection
Open a website (like https://example.com) and ensure it loads securely (`https://` and VPN icon active).

---

### 6️⃣ Disconnect VPN
When done:
```bash
protonvpn-cli disconnect
```

---
## 📊 Observations
| Test | Without VPN | With VPN |
|------|--------------|----------|
| IP Address | Local/ISP IP | Different (VPN server) |
| Speed | Normal | Slightly slower |
| Encryption | No | Yes |
| Privacy | Low | High |

---

## 🔐 VPN Encryption & Privacy
- **Encryption:** VPNs use AES-256-bit encryption to secure traffic.  
- **Tunneling Protocols:** OpenVPN, IKEv2/IPSec, WireGuard.  
- **Privacy:** Hides IP address and encrypts all online activity between user and server.

---

## 📚 VPN Benefits
- Protects from hackers on public Wi-Fi  
- Hides real IP address  
- Prevents ISP tracking  
- Enables access to restricted sites  
- Encrypts all internet traffic

---

## ⚠️ Limitations
- Slight reduction in speed  
- Free VPNs have bandwidth limits  
- Some websites block VPN traffic  
- Not 100% anonymous (VPN provider can still log)

---


## 🧾 Outcome
- Successfully installed and configured ProtonVPN on Ubuntu.  
- Verified IP change and encrypted connection.  
- Gained practical understanding of VPN setup, encryption, and privacy tools.

---

