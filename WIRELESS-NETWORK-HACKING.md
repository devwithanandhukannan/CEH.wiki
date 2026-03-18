# WIRELESS NETWORK HACKING - ULTIMATE MIND MAP CHEATSHEET

---

## 🌳 THE BIG PICTURE

```
WIRELESS NETWORK HACKING
│
├── WHAT? → Attacking Wi‑Fi networks (802.11) to gain unauthorized access
├── WHY?  → Data is airborne – easy to intercept; weak encryption; misconfigurations
├── HOW?  → Sniff packets, crack encryption keys, exploit management frames
│
├── WIRELESS NETWORK TYPES
│   ├── Extension to wired network (AP connects wireless clients)
│   ├── Multiple access points (roaming)
│   ├── LAN‑to‑LAN wireless (bridging)
│   ├── 3G/4G hotspot (cellular data shared via Wi‑Fi)
│
├── WHY IT WORKS
│   ├── Radio waves travel through air – anyone with antenna can capture
│   ├── Many networks use weak encryption (WEP) or flawed protocols (WPA2‑PSK)
│   ├── Management frames are unencrypted (deauth, disassoc)
│   └── Users connect to rogue APs with same SSID
│
├── SIMPLE ANALOGY
│   ├── Wired network = private conversation in a room
│   ├── Wireless network = shouting in a public square
│   └── Attacker = eavesdropper with a microphone (packet sniffer)
│
├── WHAT ATTACKERS CAN DO
│   ├── Capture handshake and crack password (WPA2)
│   ├── Launch deauth attacks to force reconnection (capture handshake)
│   ├── Create evil twin to steal credentials
│   ├── ARP poisoning, fragmentation, MAC spoofing
│   └── Gain full access to the internal network
│
└── COMMON ATTACK TYPES
    ├── Fragmentation attack – obtain PRGA keystream
    ├── MAC spoofing – bypass MAC filters
    ├── Disassociation / Deauthentication – DoS or force handshake capture
    ├── Man‑in‑the‑middle – intercept traffic
    ├── ARP poisoning – redirect traffic
    ├── Rogue AP / Evil twin – trick users
    └── Wi‑Jacking – browser session hijacking over Wi‑Fi
```

---

## 🖥️ LAB ENVIRONMENT MAP

```
LAB NETWORK (iLabs / simulated)
│
├── 🟦 Windows 11 Machine
│   ├── Login: Admin / Pa$$w0rd
│   ├── Role: Traffic analysis with Wireshark
│   ├── Tools: Wireshark, Npcap
│   ├── Sample capture location: E:\CEH-Tools\CEHv13 Module 16 Hacking Wireless Networks\Sample Captures
│   └── Used in: Lab 1 (Wi‑Fi Packet Analysis)
│
├── 🟩 Parrot Security Machine (10.10.1.13)
│   ├── Login: attacker / toor
│   ├── Role: Cracking WPA2 with Aircrack‑ng
│   ├── Tools: aircrack‑ng suite, terminal
│   ├── Sample captures & wordlist copied to Desktop
│   └── Used in: Lab 2 (Crack WPA2)
│
└── TARGET ACCESS POINT (ECC Labs Router)
    ├── SSID: (varies, e.g., ECC Labs)
    ├── BSSID: 22:7F:AC:6D:E6:8B (example)
    ├── Encryption: WPA2‑PSK
    ├── Password: 12345678 (set for lab)
    └── Handshake captured in WPA2crack-01.cap
```

---

## 🔑 WIRELESS CONCEPTS EXPLAINED

### 802.11 Frames & Packet Structure
```
802.11 FRAME TYPES
│
├── Management Frames
│   ├── Beacon – AP advertises itself (SSID, capabilities)
│   ├── Probe Request/Response – client searches / AP responds
│   ├── Authentication / Association
│   └── Deauthentication / Disassociation – can be forged
│
├── Control Frames
│   ├── RTS/CTS – clear channel
│   └── ACK – acknowledgment
│
└── Data Frames
    ├── Carry actual network traffic (encrypted if WPA2)
    └── 802.11 header includes BSSID, source/dest MAC
```

### WPA2‑PSK Authentication Flow
```
WPA2 4‑WAY HANDSHAKE
│
├── 1. AP → Client: ANonce (AP's random number)
├── 2. Client → AP: SNonce + MIC (Message Integrity Code)
├── 3. AP → Client: GTK + MIC (encrypted)
├── 4. Client → AP: ACK
│
└── RESULT: Both derive PTK (Pairwise Transient Key) from PSK + nonces
    └── Handshake capture contains enough info to crack PSK offline
```

### Why WPA2 Can Be Cracked
```
WEAKNESS
│
├── PSK (Pre‑Shared Key) = password
├── Handshake contains data derived from PSK
├── Attacker captures handshake (e.g., via deauth)
├── Then tries dictionary attack:
│   ├── For each word in wordlist
│   ├── Compute PMK (PBKDF2‑SHA1) using SSID
│   ├── Compare with handshake MIC
│   └── If match → password found
│
└── Complex passwords resist, but weak passwords crack quickly
```

---

## 📘 LAB 1: PERFORM WIRELESS TRAFFIC ANALYSIS

### 🔴 TASK 1: Wi‑Fi Packet Analysis using Wireshark

#### WHAT IS WIRESHARK DOING HERE
```
WIRESHARK FOR WIRELESS ANALYSIS
│
├── WHAT? → Network protocol analyzer, captures & inspects packets
├── HOW? → Uses Npcap to capture 802.11 frames (in monitor mode if adapter supports)
├── WHY? → To discover SSIDs, encryption type, MAC addresses, handshakes
│
├── CAN ANALYZE:
│   ├── Management frames (beacons, probe requests)
│   ├── Control frames
│   ├── Data frames (encrypted or plain)
│   ├── Radiotap header – signal strength, channel, etc.
│   └── WPA handshake (4‑way)
│
└── IN THIS LAB:
    ├── No wireless adapter in iLabs → use pre‑captured file
    └── Learn to read 802.11 packets, identify protocol
```

#### HOW - Step by Step (Windows 11)
```
MACHINE: Windows 11 (10.10.1.x)
│
├── PHASE 1: LOGIN & PREPARE
│   ├── Press Ctrl+Alt+Delete → login Admin / Pa$$w0rd
│   └── Networks screen → click Yes (allow discovery)
│
├── PHASE 2: LAUNCH WIRESHARK
│   ├── Click Windows Search → type "Wireshark" → launch
│   ├── If Software Update window appears → click Skip this version
│
├── PHASE 3: OPEN CAPTURE FILE
│   ├── Menu: File → Open
│   ├── Navigate to: E:\CEH-Tools\CEHv13 Module 16 Hacking Wireless Networks\Sample Captures
│   ├── Select: WPA2crack-01.cap → Open
│
├── PHASE 4: ANALYZE PACKETS
│   ├── Observe packets listed in main pane
│   ├── Look at Protocol column – many show "802.11"
│   │   └── 802.11 indicates wireless packets
│   ├── Expand any 802.11 packet → see Radiotap header, MAC addresses, etc.
│   ├── Use filter bar to narrow: e.g., `wlan.fc.type_subtype == 0x08` (beacon)
│   └── Find SSID, BSSID, encryption info in beacon frames
│
└── PHASE 5: DOCUMENT FINDINGS
    ├── Note: Protocol = 802.11 (answer to question)
    ├── Close Wireshark when done
```

#### WIRESHARK FILTERS FOR WIRELESS
```
FILTER                     │ DESCRIPTION
───────────────────────────┼─────────────────────────────
wlan.fc.type == 0          │ Management frames
wlan.fc.type == 1          │ Control frames
wlan.fc.type == 2          │ Data frames
wlan.fc.type_subtype == 8  │ Beacon frames
wlan.fc.type_subtype == 12 │ Deauthentication frames
eapol                      │ WPA handshake (EAPOL packets)
wlan.bssid == XX:XX:XX:XX  │ Filter by BSSID
wlan.sa == XX:XX:XX:XX     │ Source MAC address
```

---

## 📘 LAB 2: PERFORM WIRELESS ATTACKS

### 🔴 TASK 1: Crack a WPA2 Network using Aircrack‑ng

#### WHAT IS AIRCRACK‑NG
```
AIRCRACK‑NG SUITE
│
├── WHAT? → Set of tools for auditing wireless networks
├── COMPONENTS:
│   ├── aircrack‑ng   – cracks WEP/WPA2 keys (dictionary attack)
│   ├── airodump‑ng   – captures raw 802.11 frames
│   ├── aireplay‑ng   – injects packets (deauth, ARP replay)
│   ├── airmon‑ng     – enables monitor mode on wireless interface
│   └── airbase‑ng    – creates rogue AP
│
├── HOW IT CRACKS WPA2:
│   ├── 1. Capture handshake (4‑way) with airodump‑ng
│   ├── 2. Run aircrack‑ng with wordlist against capture
│   ├── 3. Computes PMK for each word, compares with handshake
│   └── 4. If word matches → password revealed
│
└── IN THIS LAB:
    ├── No wireless adapter → use pre‑captured handshake file
    ├── Use provided wordlist password.txt
    └── Crack password = 12345678
```

#### HOW - Step by Step (Parrot Security)
```
MACHINE: Parrot Security (10.10.1.13)
│
├── PHASE 1: COPY SAMPLE FILES TO DESKTOP
│   ├── Login: attacker / toor
│   ├── Go to Places → Desktop (or navigate to /home/attacker/Desktop)
│   ├── Open another window: navigate to CEHv13 Module 16 Hacking Wireless Networks
│   ├── Select Sample Captures and Wordlist folders → Ctrl+C
│   ├── Go back to Desktop → Ctrl+V
│   ├── Close windows
│
├── PHASE 2: OPEN TERMINAL & BECOME ROOT
│   ├── Right‑click Desktop → Open Terminal
│   └── sudo su (password: toor)
│
├── PHASE 3: RUN AIRCRACK‑NG CRACKING COMMAND
│   ├── COMMAND:
│   │   └── aircrack‑ng -a2 -b 22:7F:AC:6D:E6:8B -w /home/attacker/Desktop/Wordlist/password.txt '/home/attacker/Desktop/Sample Captures/WPA2crack-01.cap'
│   │
│   ├── FLAGS EXPLANATION:
│   │   ├── -a2       → WPA/WPA2 attack mode
│   │   ├── -b BSSID  → target AP MAC address
│   │   ├── -w wordlist → dictionary file
│   │   └── capture file → path to .cap containing handshake
│   │
│   ├── What happens:
│   │   ├── aircrack‑ng reads the capture, finds handshake
│   │   ├── Starts testing words from password.txt
│   │   └── When match found, displays "KEY FOUND! [ 12345678 ]"
│   │
│   └── SCREENSHOT OUTPUT:
│       (example) "KEY FOUND! [ 12345678 ]"
│
├── PHASE 4: VERIFY CRACKED PASSWORD
│   ├── Password = 12345678 (as set on router)
│   └── Document result (answer to question)
│
└── NOTE: If password were complex, cracking could take hours/days
```

#### AIRCRACK‑NG COMMAND REFERENCE
```bash
# Basic WPA2 cracking command
aircrack‑ng -a2 -b <BSSID> -w <wordlist> <capture.cap>

# Example with paths
aircrack‑ng -a2 -b 22:7F:AC:6D:E6:8B -w /home/attacker/Desktop/Wordlist/password.txt '/home/attacker/Desktop/Sample Captures/WPA2crack-01.cap'

# If you have multiple BSSIDs in capture, specify -b
# To crack without specifying BSSID (auto‑choose)
aircrack‑ng -w wordlist.txt capture.cap
```

#### HOW A HANDSHAKE IS CAPTURED (Real World)
```
REAL ATTACK STEPS (if adapter available)
│
├── 1. airmon‑ng start wlan0       → enable monitor mode (creates wlan0mon)
├── 2. airodump‑ng wlan0mon        → find target AP, note channel & BSSID
├── 3. airodump‑ng -c <channel> --bssid <BSSID> -w capture wlan0mon
│      → capture traffic to file
├── 4. aireplay‑ng -0 5 -a <BSSID> wlan0mon
│      → send 5 deauth packets to force client reconnection (capture handshake)
├── 5. Wait for handshake in airodump display (top right shows "WPA handshake")
└── 6. Run aircrack‑ng with wordlist
```

---

## 🛠️ OTHER WIRELESS TOOLS MENTIONED

| Tool                          | Purpose                                  | Website                             |
|-------------------------------|------------------------------------------|-------------------------------------|
| AirMagnet WiFi Analyzer PRO   | Wi‑Fi analysis, troubleshooting          | https://www.netally.com             |
| SteelCentral Packet Analyzer  | Deep packet inspection                   | https://www.riverbed.com            |
| Omnipeek Network Protocol Analyzer | Packet capture & analysis            | https://www.liveaction.com          |
| CommView for Wi‑Fi            | Wi‑Fi sniffer and analyzer               | https://www.tamos.com               |
| hashcat                       | Advanced password recovery (GPU‑based)   | https://hashcat.net                 |
| Portable Penetrator           | All‑in‑one wireless audit tool           | https://www.secpoint.com            |
| WepCrackGui                   | GUI for WEP/WPA cracking                 | https://sourceforge.net             |

---

## ❓ ANSWERS TO LAB QUESTIONS

```
Q 16.1.1.1 – Protocol that indicates wireless packets in Wireshark?
ANSWER: 802.11

Q 16.2.1.1 – Key found when cracking WPA2 network using Aircrack‑ng?
ANSWER: 12345678
```

---

## 🧩 HOW THE TWO LABS CONNECT

```
COMPLETE WIRELESS HACKING PROCESS
│
├── LAB 1: RECONNAISSANCE / ANALYSIS
│   ├── Capture & analyze Wi‑Fi traffic (Wireshark)
│   ├── Identify SSID, BSSID, encryption type (WPA2)
│   ├── Discover handshake presence
│   └── Gather intelligence for attack
│
└── LAB 2: EXPLOITATION
    ├── Use captured handshake (WPA2crack-01.cap)
    ├── Apply dictionary attack with aircrack‑ng
    ├── Crack the PSK (12345678)
    └── Gain ability to connect to network (full access)

PROGRESSION:
Packet Capture → Handshake Extraction → Password Cracking → Network Access
```

---

## 🔄 WIRELESS ATTACK LIFECYCLE (FULL FLOW)

```
                    WIRELESS PENETRATION TESTING LIFECYCLE

    ┌─────────────────────────────────────────────────────────┐
    │                                                         │
    │  1. PLANNING & DISCOVERY                                │
    │     ├── War driving / site survey                       │
    │     ├── Identify target APs and clients                 │
    │     └── Note SSID, BSSID, channel, encryption           │
    │                                                         │
    │  2. PACKET CAPTURE                                       │
    │     ├── Put wireless adapter in monitor mode            │
    │     ├── Use airodump‑ng / Wireshark to capture traffic  │
    │     └── Wait for or force handshake (deauth attack)     │
    │                                                         │
    │  3. CRACKING                                             │
    │     ├── Run aircrack‑ng / hashcat with wordlist         │
    │     ├── If password weak → cracked                      │
    │     └── If not, try larger wordlists, rules, or brute‑force│
    │                                                         │
    │  4. ACCESS & PIVOT                                       │
    │     ├── Connect to network using cracked PSK            │
    │     ├── Perform internal scans, ARP spoofing, etc.      │
    │     └── Gain further access (servers, data)             │
    │                                                         │
    │  5. REPORTING                                            │
    │     ├── Document vulnerabilities found                  │
    │     ├── Provide remediation steps                       │
    │     └── Suggest stronger encryption (WPA3)              │
    │                                                         │
    └─────────────────────────────────────────────────────────┘
```

---

## 🛡️ WIRELESS SECURITY DEFENSE CHEATSHEET

```
HOW TO PROTECT YOUR WIRELESS NETWORK
│
├── ENCRYPTION & AUTHENTICATION
│   ├── Use WPA3 if available (harder to crack)
│   ├── If WPA2, use strong, complex PSK (20+ random characters)
│   ├── Disable WPS (Wi‑Fi Protected Setup)
│   └── Implement 802.1X (Enterprise) with RADIUS for larger orgs
│
├── HARDENING ACCESS POINTS
│   ├── Change default admin credentials
│   ├── Disable SSID broadcast? (not strong security, but reduces casual discovery)
│   ├── Enable MAC filtering? (easily bypassed, but adds minor hurdle)
│   └── Keep firmware updated
│
├── MONITORING & DETECTION
│   ├── Use Wireless Intrusion Prevention System (WIPS)
│   ├── Regularly scan for rogue APs
│   ├── Monitor for deauth floods, evil twins
│   └── Check logs for unusual client connections
│
└── USER AWARENESS
    ├── Train users not to connect to unknown networks
    ├── Use VPN when on public Wi‑Fi
    └── Disable auto‑connect to open networks
```

---

## 🔑 KEY COMMAND SUMMARY

```bash
# On Windows 11 (Wireshark) – open capture file
# File → Open → select .cap → analyze

# On Parrot (as root)
sudo su

# Copy sample folders (already done in lab)
cp -r /path/to/Sample\ Captures /home/attacker/Desktop/
cp -r /path/to/Wordlist /home/attacker/Desktop/

# Crack WPA2 handshake
aircrack-ng -a2 -b 22:7F:AC:6D:E6:8B -w /home/attacker/Desktop/Wordlist/password.txt '/home/attacker/Desktop/Sample Captures/WPA2crack-01.cap'

# If you need to check handshake in capture (without cracking)
aircrack-ng '/home/attacker/Desktop/Sample Captures/WPA2crack-01.cap'
```

---

## 💡 REMEMBER THESE FOREVER

```
1.  802.11 = wireless protocol indicator in Wireshark.
2.  WPA2 handshake (4‑way) is needed for offline cracking.
3.  Aircrack‑ng uses dictionary attack – wordlist quality matters.
4.  Deauth attack forces clients to reconnect, revealing handshake.
5.  Monitor mode allows capturing all Wi‑Fi traffic (not just your own).
6.  BSSID = MAC of access point, ESSID = network name (SSID).
7.  Radiotap header contains physical layer info (signal, channel).
8.  WPA2‑PSK with weak password (12345678) cracks instantly.
9.  Defense: use WPA3 or complex PSK, enable WIPS.
10. Sample captures are great for learning without hardware.
11. Always document findings: SSID, BSSID, encryption, password.
12. For real pentests, use a compatible wireless adapter (e.g., Alfa).
13. Wireshark filters (e.g., `eapol`) help isolate handshake.
14. Never share your PSK; use enterprise authentication if possible.
15. Ethical hackers help organizations fix these flaws before real attackers exploit them.
```
