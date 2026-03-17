# SESSION HIJACKING - ULTIMATE MIND MAP CHEATSHEET

---

## 🌳 THE BIG PICTURE

```
SESSION HIJACKING
│
├── WHAT? → Stealing or taking over someone's ACTIVE session
├── WHY?  → Access their account WITHOUT knowing their password
├── HOW?  → Steal/guess session ID, intercept traffic, modify requests
│
├── WHAT IS A SESSION?
│   ├── When you login to a website, server gives you a SESSION ID
│   ├── Session ID = your "digital ticket" proving you're logged in
│   ├── Browser sends this ID with every request
│   ├── Server checks ID and says "yes, this is the real user"
│   └── If attacker STEALS this ID → server thinks attacker IS you
│
├── TWO TYPES:
│   │
│   ├── ACTIVE SESSION HIJACKING
│   │   ├── Attacker finds an active session
│   │   ├── Takes it OVER completely
│   │   └── Kicks the real user out
│   │
│   └── PASSIVE SESSION HIJACKING
│       ├── Attacker hijacks session
│       ├── Does NOT take over
│       ├── Just WATCHES and RECORDS all traffic
│       └── Spy mode - victim doesn't know
│
├── TWO LEVELS:
│   │
│   ├── APPLICATION LEVEL
│   │   ├── Targets HTTP sessions
│   │   ├── Steals session IDs / cookies
│   │   └── Controls user's web session
│   │
│   └── NETWORK LEVEL
│       ├── Targets TCP/IP connections
│       ├── Intercepts network packets
│       └── Prevented by IPsec, SSL, SSH
│
├── WHAT ATTACKERS CAN DO:
│   ├── Access victim's account
│   ├── Steal sensitive information
│   ├── Perform actions as the victim
│   ├── Launch MITM attacks
│   └── Launch DoS attacks
│
└── SIMPLE ANALOGY:
    ├── You go to a movie theater
    ├── You show your ticket and go inside
    ├── Someone STEALS your ticket stub
    ├── They come back pretending to be you
    └── Theater lets them in because they have YOUR ticket
```

---

## 🖥️ LAB ENVIRONMENT MAP

```
NETWORK: 10.10.1.0/24
│
├── 🟩 Windows 11 (10.10.1.11)
│   ├── Login: Admin / Pa$$w0rd
│   ├── Role: ATTACKER in Lab 1 (runs Caido & Hetty)
│   │         VICTIM in Lab 2 (being sniffed)
│   ├── Tools: Caido, Hetty, Wireshark
│   └── Used in: All Labs
│
├── 🟦 Windows Server 2019 (10.10.1.19)
│   ├── Login: Administrator / Pa$$w0rd
│   ├── Role: VICTIM in Lab 1 Task 1 (Caido)
│   ├── Browser: Firefox (with proxy configured)
│   └── Used in: Lab 1 Task 1
│
├── 🟪 Windows Server 2022 (10.10.1.22)
│   ├── Login: Administrator / Pa$$w0rd
│   ├── Role: VICTIM in Lab 1 Task 2 (Hetty)
│   ├── Browser: Chrome (with proxy configured)
│   └── Used in: Lab 1 Task 2
│
├── 🟥 Parrot Security (10.10.1.13)
│   ├── Login: attacker / toor
│   ├── Role: ATTACKER in Lab 2 (bettercap sniffing)
│   ├── Tools: bettercap
│   └── Used in: Lab 2
│
└── WEBSITES USED:
    ├── www.moviescope.com (target website)
    ├── www.goodshopping.com (redirect destination)
    └── Credentials: sam / test
```

---

## 🔑 KEY CONCEPTS EXPLAINED SIMPLY

### How Sessions Work
```
NORMAL SESSION FLOW:
│
├── STEP 1: User opens website
├── STEP 2: User types username + password
├── STEP 3: Server verifies credentials
├── STEP 4: Server creates SESSION ID (random string)
├── STEP 5: Server sends Session ID to browser (as cookie)
├── STEP 6: Browser stores Session ID
├── STEP 7: Every future request includes Session ID
├── STEP 8: Server checks ID → "Yes, this is the logged-in user"
│
└── SESSION ID EXAMPLE:
    └── PHPSESSID=abc123xyz789def456
        (This is your "digital identity card")
```

### How Hijacking Works
```
HIJACKED SESSION FLOW:
│
├── STEP 1: Victim logs into website normally
├── STEP 2: Server gives victim Session ID
├── STEP 3: Attacker INTERCEPTS the Session ID
│   ├── Method 1: Sniffing network traffic
│   ├── Method 2: Proxy interception
│   ├── Method 3: Cross-site scripting (XSS)
│   └── Method 4: Guessing/brute-forcing
├── STEP 4: Attacker uses STOLEN Session ID
├── STEP 5: Server thinks attacker IS the victim
└── STEP 6: Attacker has full access to victim's account
```

### Three Phases of Session Hijacking
```
PHASE 1: TRACKING THE CONNECTION
├── Use sniffer to find victim and server
├── Scan network with Nmap
└── Find target with predictable TCP sequence

PHASE 2: DESYNCHRONIZING THE CONNECTION
├── Break the sync between client and server
├── Server's sequence number ≠ client's acknowledgment number
└── Connection becomes unstable

PHASE 3: INJECTING ATTACKER'S PACKET
├── Attacker inserts own data into the connection
├── Acts as man-in-the-middle
├── Reads, modifies, and injects data
└── Controls the session
```

---

## 📘 LAB 1: PERFORM SESSION HIJACKING

### 🔴 TASK 1: SESSION HIJACKING USING CAIDO

#### WHAT IS CAIDO
```
CAIDO:
│
├── WHAT? → Web security testing proxy tool
├── LIKE? → Similar to Burp Suite (but open-source)
├── PURPOSE → Intercept, view, and modify web traffic
│
├── KEY FEATURES:
│   ├── Intercept → Catch requests/responses in real-time
│   ├── Forward → Send captured request to server
│   ├── Tamper → Modify requests before forwarding
│   ├── Sitemap → Map out website structure
│   ├── History → View all captured traffic
│   └── Automate → Test with wordlists
│
└── HOW IT WORKS:
    ├── Sits BETWEEN victim's browser and web server
    ├── All traffic passes THROUGH Caido
    ├── Attacker can READ everything
    ├── Attacker can CHANGE anything
    └── Then forwards to the server
```

#### WHAT THIS ATTACK DOES
```
THE ATTACK:
│
├── Victim wants to visit: www.moviescope.com
├── Attacker intercepts the request
├── Attacker CHANGES the request to: www.goodshopping.com
├── Server receives request for goodshopping.com
├── Server sends back goodshopping.com page
├── Victim sees goodshopping.com BUT address bar shows moviescope.com
│
└── VICTIM IS TRICKED!
    ├── Thinks they're on moviescope.com
    ├── Actually seeing goodshopping.com
    └── Any credentials entered go through attacker
```

#### HOW - Step by Step
```
PHASE 1: SET UP CAIDO ON ATTACKER (Windows 11)
│
├── STEP 1: Flush DNS cache
│   ├── Open Command Prompt as Administrator
│   ├── Run: ipconfig /flushdns
│   └── Close Command Prompt
│
├── STEP 2: Launch Caido
│   ├── Search "Caido" in Windows search
│   └── Launch it
│
├── STEP 3: Configure listening
│   ├── Click menu beside "Start" button → Edit
│   ├── Select "All interfaces (0.0.0.0)"
│   │   (This lets Caido listen on ALL network interfaces)
│   └── Click Save
│
├── STEP 4: Start Caido
│   └── Click Start button
│
├── STEP 5: Create Account (first time only)
│   ├── Click "Don't have an account?"
│   ├── Fill in details → Create account
│   ├── Check email for verification code
│   ├── Enter code in Caido
│   └── Account activated
│
├── STEP 6: Login
│   ├── Click Login
│   ├── Enter credentials
│   └── Click Login
│
├── STEP 7: Register Instance
│   ├── Type: Session Hijacking
│   ├── Click Register
│   ├── Click Allow
│   └── Close browser, return to app
│
├── STEP 8: Create Project
│   ├── Click "+ Create a project"
│   ├── Name: Session Hijacking
│   └── Click Create
│
├── STEP 9: Enable Interception
│   ├── Click "Intercept" in left pane
│   ├── Click Forwarding icon
│   └── Wait until it changes to "Queuing" (green → red)
│       (Now Caido will TRAP all requests)
│
└── Caido is ready and waiting for victim traffic


PHASE 2: CONFIGURE PROXY ON VICTIM (Windows Server 2019)
│
├── STEP 1: Install CA Certificate
│   ├── Open Firefox browser
│   ├── Go to: http://10.10.1.11:8080/ca.crt
│   └── Certificate downloads automatically
│
├── STEP 2: Import CA Certificate
│   ├── Firefox → Settings
│   ├── Search "Certificates" → View Certificates
│   ├── Go to Authorities tab
│   ├── Click Import
│   ├── Select downloaded ca.crt file → Open
│   ├── Check "Trust this CA to identify websites"
│   └── Click OK → OK
│
├── STEP 3: Configure Proxy
│   ├── Firefox → Settings
│   ├── Search "proxy" → open proxy settings
│   ├── Select "Manual proxy configuration"
│   ├── HTTP Proxy: 10.10.1.11
│   ├── Port: 8080
│   ├── Check "Also use this proxy for HTTPS"
│   └── Click OK
│
└── STEP 4: Visit Target Website
    ├── Open new tab
    ├── Type: www.moviescope.com
    └── Press Enter


PHASE 3: HIJACK THE SESSION (Back on Windows 11)
│
├── STEP 1: Observe captured requests
│   └── Caido shows victim's requests for moviescope.com
│
├── STEP 2: Modify each GET request
│   ├── Find GET requests for www.moviescope.com
│   ├── Change www.moviescope.com → www.goodshopping.com
│   └── Click Forward
│
├── STEP 3: Repeat for ALL captured requests
│   ├── Keep modifying each GET request
│   ├── Forward each one after modification
│   └── Switch to victim machine to check progress
│
└── STEP 4: Verify on victim machine
    ├── Switch to Windows Server 2019
    ├── Address bar shows: www.moviescope.com
    ├── BUT page displays: www.goodshopping.com
    └── SESSION HIJACKED!


PHASE 4: CLEAN UP (Windows Server 2019)
│
├── Firefox → Settings → search "proxy"
├── Select "No Proxy"
└── Click OK
```

#### ATTACK FLOW VISUAL
```
VICTIM (Win Server 2019)        CAIDO (Windows 11)         WEB SERVER
Browser                         10.10.1.11:8080
│                                    │                        │
├─ Request: moviescope.com ────→    │                        │
│                                    ├─ INTERCEPTS request    │
│                                    ├─ CHANGES to            │
│                                    │  goodshopping.com      │
│                                    ├─ FORWARDS modified ──→ │
│                                    │                        ├─ Sends
│                                    │                        │  goodshopping
│                                    │    ◄── Response ───────┤  page
│    ◄── goodshopping page ─────    │                        │
│                                    │                        │
├─ Address bar: moviescope.com       │                        │
├─ Content: goodshopping.com        │                        │
└─ VICTIM IS FOOLED                 │                        │
```

---

### 🔴 TASK 2: INTERCEPT HTTP TRAFFIC USING HETTY

#### WHAT IS HETTY
```
HETTY:
│
├── WHAT? → Open-source HTTP toolkit for security research
├── LIKE? → Alternative to Burp Suite Pro
├── PURPOSE → Intercept, capture, and analyze HTTP traffic
│
├── KEY FEATURES:
│   ├── Proxy logs → Records all HTTP traffic
│   ├── MITM attack → Man-in-the-middle interception
│   ├── Create/edit requests → Manual request crafting
│   ├── Replay requests → Resend captured requests
│   ├── Project management → Organize different tests
│   └── Runs on: http://localhost:8080
│
└── DIFFERENCE FROM CAIDO:
    ├── Hetty = simpler, web-based interface
    ├── Caido = more features, desktop application
    └── Both do the same basic job: intercept traffic
```

#### WHAT THIS ATTACK DOES
```
THE ATTACK:
│
├── Hetty sits between victim and web server
├── ALL traffic passes through Hetty
├── Hetty LOGS everything
├── Including POST requests (login forms)
├── Attacker reads the logs
│
└── FINDS:
    ├── Username: sam
    ├── Password: test
    └── Now can login as the victim!
```

#### HOW - Step by Step
```
PHASE 1: SET UP HETTY ON ATTACKER (Windows 11)
│
├── STEP 1: Launch Hetty
│   ├── Navigate to: E:\CEH-Tools\CEHv13 Module 11
│   │   Session Hijacking\Hetty\
│   ├── Double-click: hetty.exe
│   └── Command Prompt window appears (Hetty initializing)
│
├── STEP 2: Open Hetty Dashboard
│   ├── Open Firefox browser
│   ├── Go to: http://localhost:8080
│   └── Hetty dashboard appears
│
├── STEP 3: Create Project
│   ├── Click "MANAGE PROJECTS"
│   ├── Type project name: Moviescope
│   ├── Click "+ CREATE & OPEN PROJECT"
│   └── Status shows "Active"
│
├── STEP 4: Open Proxy Logs
│   ├── Click Proxy logs icon in left pane
│   └── Proxy logs page appears (empty for now)
│
└── Hetty is ready and listening on port 8080


PHASE 2: CONFIGURE PROXY ON VICTIM (Windows Server 2022)
│
├── STEP 1: Open Chrome Settings
│   ├── Click three dots menu → Settings
│   └── Settings page appears
│
├── STEP 2: Navigate to Proxy Settings
│   ├── Click "System" in left pane
│   └── Click "Open your computer's proxy settings"
│
├── STEP 3: Configure Manual Proxy
│   ├── Under "Use a proxy server" → turn ON
│   ├── Address: 10.10.1.11
│   ├── Port: 8080
│   └── Click Save
│
└── STEP 4: Browse to Target Website
    ├── Open new tab
    ├── Go to: http://www.moviescope.com
    └── Website loads (traffic going through Hetty)


PHASE 3: CAPTURE CREDENTIALS
│
├── ON VICTIM (Windows Server 2022):
│   ├── On MovieScope website
│   ├── Login with: sam / test
│   └── Credentials sent through proxy
│
└── ON ATTACKER (Windows 11):
    ├── STEP 1: Check Proxy logs in Hetty
    │   └── See all captured HTTP requests
    │
    ├── STEP 2: Find the POST request
    │   └── Look for POST log for moviescope.com
    │
    ├── STEP 3: Click on the POST request
    │   └── Details appear in lower section
    │
    └── STEP 4: Click "Body" tab under POST section
        └── SEE CAPTURED CREDENTIALS:
            ├── Username: sam
            └── Password: test


PHASE 4: CLEAN UP (Windows Server 2022)
│
├── Go back to Settings → System → Proxy
├── Turn proxy OFF
└── Close all windows
```

#### ATTACK FLOW VISUAL
```
VICTIM (Win Server 2022)        HETTY (Windows 11)         WEB SERVER
Chrome Browser                  localhost:8080              moviescope.com
│                                    │                        │
├─ Browse moviescope.com ──────→    │                        │
│                                    ├─ LOGS request          │
│                                    ├─ Forwards to server ─→ │
│                                    │                        ├─ Login page
│    ◄── Login page ───────────     │◄── Response ───────────┤
│                                    │                        │
├─ Types: sam / test                │                        │
├─ Clicks Login                     │                        │
├─ POST request sent ─────────→    │                        │
│                                    ├─ CAPTURES credentials  │
│                                    ├─ LOGS: sam / test      │
│                                    ├─ Forwards to server ─→ │
│                                    │                        ├─ Login OK
│    ◄── Logged in ────────────     │◄── Response ───────────┤
│                                    │                        │
└─ Victim logged in normally        │                        │
                                    └─ ATTACKER HAS:
                                       Username: sam
                                       Password: test
```

#### KEY DIFFERENCES: CAIDO vs HETTY
```
FEATURE          │ CAIDO                  │ HETTY
─────────────────┼────────────────────────┼──────────────────────
Type             │ Desktop application    │ Web-based (localhost)
Interface        │ Native app window      │ Browser dashboard
URL              │ N/A                    │ http://localhost:8080
Proxy Port       │ 8080                   │ 8080
Victim Browser   │ Firefox                │ Chrome
Victim Machine   │ Win Server 2019        │ Win Server 2022
Attack Method    │ Modify requests        │ Log and read traffic
What we did      │ Changed destination    │ Captured credentials
CA Certificate   │ Required               │ Not needed (HTTP only)
```

---

## 📘 LAB 2: DETECT SESSION HIJACKING

### 🔴 TASK 1: DETECT USING WIRESHARK

#### WHAT IS BETTERCAP
```
BETTERCAP:
│
├── WHAT? → Network attack and monitoring tool
├── PURPOSE → Perform MITM attacks, sniff traffic
├── PLATFORM → Linux (Parrot Security)
│
├── KEY MODULES:
│   ├── net.probe → Sends probe packets to find hosts
│   ├── net.recon → Reads ARP table to detect hosts
│   └── net.sniff → Captures network packets
│
└── HOW IT ATTACKS:
    ├── Sends ARP packets to ALL hosts
    ├── Tells everyone "I am the gateway"
    ├── All traffic goes THROUGH attacker
    └── Classic ARP-based session hijacking
```

#### WHAT WE ARE DETECTING
```
DETECTION CONCEPT:
│
├── When bettercap runs, it sends TONS of ARP packets
├── These ARP packets are broadcast to all hosts
├── Normal network has FEW ARP packets
├── Hijacked network has HUGE number of ARP packets
│
├── SIGN OF SESSION HIJACKING:
│   ├── Massive ARP traffic from one IP
│   ├── One machine claiming to be ALL IP addresses
│   ├── All traffic routing through one machine
│   └── ARP broadcast storms
│
└── Wireshark can SEE all this abnormal ARP traffic
    └── = DETECTION!
```

#### HOW - Step by Step
```
PHASE 1: SET UP DETECTION (Windows 11 - Victim)
│
├── STEP 1: Launch Wireshark
│   ├── Search "Wireshark" in Windows search
│   └── Launch it
│
├── STEP 2: Start Capturing
│   ├── Select primary interface (Ethernet)
│   └── Start capture (blue shark fin)
│
└── Leave Wireshark running and capturing


PHASE 2: LAUNCH ATTACK (Parrot Security - Attacker)
│
├── STEP 1: Open Terminal and become root
│   ├── sudo su
│   └── Password: toor
│   └── cd
│
├── STEP 2: Launch bettercap
│   └── bettercap -iface eth0
│       └── -iface eth0 = use this network interface
│
├── STEP 3: Enable probe module
│   └── Type: net.probe on
│       └── Sends probe packets to discover hosts
│
├── STEP 4: Enable recon module
│   └── Type: net.recon on
│       └── Reads ARP table to find active hosts
│
├── STEP 5: Enable sniffing module
│   └── Type: net.sniff on
│       └── Starts capturing all network traffic
│
└── bettercap is now actively hijacking sessions
    └── Sending ARP packets to all hosts


PHASE 3: DETECT THE ATTACK (Windows 11 - Victim)
│
├── STEP 1: Switch to Windows 11
│
├── STEP 2: Look at Wireshark
│   ├── See HUGE number of ARP packets
│   ├── All coming from 10.10.1.13 (attacker)
│   └── ARP broadcast requests everywhere
│
├── STEP 3: Analyze the packets
│   │
│   ├── WHAT YOU SEE:
│   │   ├── Massive ARP traffic
│   │   ├── 10.10.1.13 asking about ALL IP addresses
│   │   ├── One machine acting as client for ALL IPs
│   │   └── Abnormal ARP broadcast pattern
│   │
│   └── WHAT THIS MEANS:
│       ├── 10.10.1.13 is trying to intercept ALL traffic
│       ├── All packets from victim → go to attacker first
│       ├── All packets from gateway → go to attacker first
│       └── = MAN-IN-THE-MIDDLE = SESSION HIJACKING
│
└── SESSION HIJACKING DETECTED!
```

#### DETECTION FLOW VISUAL
```
NORMAL NETWORK:
Victim ←──→ Gateway ←──→ Internet
(Few ARP packets, direct communication)

HIJACKED NETWORK:
Victim ←──→ ATTACKER ←──→ Gateway ←──→ Internet
             10.10.1.13
(TONS of ARP packets, all traffic routed through attacker)

WIRESHARK SHOWS:
┌─────────────────────────────────────────┐
│ ARP  10.10.1.13  Who has 10.10.1.1?    │
│ ARP  10.10.1.13  Who has 10.10.1.2?    │
│ ARP  10.10.1.13  Who has 10.10.1.3?    │
│ ARP  10.10.1.13  Who has 10.10.1.4?    │
│ ARP  10.10.1.13  Who has 10.10.1.5?    │
│ ... hundreds more ARP packets ...       │
│ ARP  10.10.1.13  Who has 10.10.1.254?  │
└─────────────────────────────────────────┘
= SUSPICIOUS! = SESSION HIJACKING DETECTED!
```

#### DETECTION METHODS SUMMARY
```
TWO METHODS TO DETECT SESSION HIJACKING:
│
├── 1. MANUAL METHOD (what we did)
│   ├── Use packet sniffer (Wireshark)
│   ├── Capture network packets
│   ├── Look for abnormal ARP traffic
│   ├── Filter and analyze packets
│   └── Human identifies the attack
│
└── 2. AUTOMATIC METHOD
    ├── Use IDS (Intrusion Detection System)
    ├── Use IPS (Intrusion Prevention System)
    ├── System monitors incoming traffic
    ├── Compares against attack signatures
    ├── IDS → generates ALERT
    └── IPS → BLOCKS the traffic
```

---

## 📋 ALL COMMANDS IN ONE PLACE

### Bettercap Commands (Parrot Security)
```bash
# Become root
sudo su
# Password: toor
cd

# Launch bettercap
bettercap -iface eth0

# Inside bettercap:
net.probe on      # Send probes to find hosts
net.recon on      # Detect hosts via ARP table
net.sniff on      # Start sniffing traffic
```

### Windows Commands
```cmd
# Flush DNS cache (Windows 11)
ipconfig /flushdns
```

### Proxy Settings Reference
```
CAIDO PROXY (for Firefox on Win Server 2019):
├── HTTP Proxy: 10.10.1.11
├── Port: 8080
├── Also use for HTTPS: YES
└── CA Certificate: http://10.10.1.11:8080/ca.crt

HETTY PROXY (for Chrome on Win Server 2022):
├── Address: 10.10.1.11
├── Port: 8080
└── Manual proxy setup: ON
```

### Hetty Access
```
Dashboard URL: http://localhost:8080
Executable: E:\CEH-Tools\CEHv13 Module 11 Session Hijacking\Hetty\hetty.exe
```

### Caido Setup
```
Listen on: All interfaces (0.0.0.0)
Port: 8080
```

---

## ❓ ANSWERS TO ALL QUESTIONS

```
Q 11.1.1.1 → Under which section is the Responses tab located in Caido?
ANSWER: Intercept

Q 11.1.2.1 → URL entered to open Hetty dashboard?
ANSWER: http://localhost:8080

Q 11.2.1.1 → Which protocol indicates session hijacking in Wireshark?
ANSWER: ARP
```

---

## 🧩 HOW ALL LABS CONNECT

```
COMPLETE SESSION HIJACKING UNDERSTANDING:
│
├── LAB 1 TASK 1: CAIDO (Request Modification)
│   ├── INTERCEPT victim's web requests
│   ├── MODIFY destination (moviescope → goodshopping)
│   ├── FORWARD modified request
│   ├── Victim sees WRONG website
│   └── LESSON: Attacker can control what victim sees
│
├── LAB 1 TASK 2: HETTY (Credential Capture)
│   ├── LOG all HTTP traffic through proxy
│   ├── Victim logs into website normally
│   ├── CAPTURE POST request with credentials
│   ├── READ username and password in plain text
│   └── LESSON: HTTP credentials are easy to steal
│
└── LAB 2: WIRESHARK (Detection)
    ├── Attacker uses bettercap for ARP-based hijacking
    ├── MASSIVE ARP traffic appears in Wireshark
    ├── One IP querying ALL other IPs = suspicious
    ├── DETECT the man-in-the-middle attack
    └── LESSON: Abnormal ARP traffic = session hijacking

ATTACK FLOW:
Proxy Setup → Intercept Traffic → Modify/Capture → Use Stolen Data

DEFENSE FLOW:
Monitor with Wireshark → See ARP storm → Identify attacker → Block
```

---

## 🛡️ HOW TO PREVENT SESSION HIJACKING

```
PREVENTION METHODS:
│
├── USE ENCRYPTION
│   ├── HTTPS instead of HTTP
│   ├── SSL/TLS for all connections
│   ├── IPsec for network level
│   └── SSH for remote access
│
├── SESSION SECURITY
│   ├── Use random, long session IDs
│   ├── Regenerate session ID after login
│   ├── Set session timeout (expire old sessions)
│   ├── Bind session to IP address
│   └── Use secure cookie flags (HttpOnly, Secure)
│
├── NETWORK SECURITY
│   ├── Use static ARP entries
│   ├── Enable Dynamic ARP Inspection
│   ├── Monitor for ARP storms
│   └── Use VPN for sensitive connections
│
└── USER PRACTICES
    ├── Always check for HTTPS
    ├── Don't use public WiFi for sensitive tasks
    ├── Log out when done
    └── Use two-factor authentication
```

---

## 🔑 REMEMBER THESE FOREVER

```
1.  Session ID = Your "digital identity ticket"
2.  Steal the ticket = Become the user
3.  CAIDO = Intercept and MODIFY requests
4.  HETTY = Log and READ traffic (http://localhost:8080)
5.  Bettercap = ARP-based MITM attack tool
6.  Massive ARP traffic = Session hijacking happening
7.  HTTP = Plain text = Easy to steal
8.  HTTPS = Encrypted = Safe from interception
9.  Proxy on port 8080 = Standard for interception tools
10. ARP protocol = Key indicator of session hijacking in Wireshark
```