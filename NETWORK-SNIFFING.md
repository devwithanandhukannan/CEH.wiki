# NETWORK SNIFFING - ULTIMATE MIND MAP CHEATSHEET

---

## 🌳 THE BIG PICTURE

```
NETWORK SNIFFING
│
├── WHAT? → Capturing data packets traveling across a network
├── WHY?  → Steal passwords, spy on traffic, test network security
├── HOW?  → Using tools that put network card in "listen to everything" mode
│
├── TWO TYPES
│   ├── PASSIVE → Just listen (hub networks, old style)
│   └── ACTIVE  → Trick the switch first then listen (modern networks)
│
├── WHO DOES IT?
│   ├── Hackers → Steal data
│   └── Ethical Hackers → Find weaknesses and fix them
│
└── WHAT CAN BE SNIFFED?
    ├── Passwords (HTTP, FTP, Telnet)
    ├── Emails (SMTP, POP, IMAP)
    ├── Chat sessions
    ├── Web browsing activity
    └── DNS queries
```

---

## 🖥️ LAB ENVIRONMENT MAP

```
NETWORK: 10.10.1.0/24
│
├── 🟦 Windows Server 2019 (10.10.1.19)
│   ├── Login: Administrator / Pa$$w0rd
│   ├── Role: Attacker machine for ARP poisoning
│   ├── Tools: Cain & Abel, Wireshark
│   └── Used in: Lab 2 and Lab 3
│
├── 🟩 Windows 11 (10.10.1.11)
│   ├── Login: Admin / Pa$$w0rd  OR  Jason / qwerty
│   ├── Role: Victim machine
│   └── Used in: Lab 1, Lab 2, Lab 3
│
├── 🟥 Parrot Security (10.10.1.13)
│   ├── Login: attacker / toor
│   ├── Role: Attacker machine for MAC flooding and DHCP attacks
│   ├── Tools: macof, Yersinia, Wireshark, hping3
│   └── Used in: Lab 1, Lab 3
│
└── 🟨 Ubuntu
    ├── Login: Ubuntu / toor
    ├── Role: Detection machine
    ├── Tools: Nmap
    └── Used in: Lab 3
```

---

## 📘 LAB 1: ACTIVE SNIFFING

### What is Active Sniffing?
```
Normal Switch Behavior:
    Computer A sends data → Switch → ONLY sends to Computer B
    Other computers see NOTHING

After Active Sniffing Attack:
    Computer A sends data → Switch CONFUSED → Sends to EVERYONE
    Attacker sees EVERYTHING
```

---

### 🔴 TASK 1: MAC FLOODING (using macof)

#### WHAT
```
MAC Flooding = Sending thousands of FAKE MAC addresses to a switch
│
├── WHAT HAPPENS?
│   ├── Switch has a memory table called CAM table
│   ├── CAM table stores which device is on which port
│   ├── CAM table has LIMITED space
│   ├── You FLOOD it with fake entries
│   ├── Table gets FULL
│   ├── Switch PANICS
│   └── Switch starts acting like a HUB (sends everything everywhere)
│
└── WHY DO THIS?
    └── Now attacker can see ALL traffic on the network
```

#### HOW - Step by Step
```
Machine Used: Parrot Security (10.10.1.13)
│
├── STEP 1: Open Wireshark
│   ├── Applications → Pentesting → Information Gathering → Wireshark
│   ├── Enter password: toor
│   ├── Start capturing on eth0
│   └── Leave it running (to see results later)
│
├── STEP 2: Open Terminal
│   ├── Type: sudo su
│   ├── Enter password: toor
│   └── Type: cd
│
├── STEP 3: Run the Attack
│   │
│   ├── BASIC COMMAND:
│   │   └── macof -i eth0 -n 10
│   │       ├── macof     = the flooding tool
│   │       ├── -i eth0   = use this network interface
│   │       └── -n 10     = send 10 packets
│   │
│   └── TARGET SPECIFIC MACHINE:
│       └── macof -i eth0 -d 10.10.1.11
│           └── -d = destination IP address
│
├── STEP 4: See Results in Wireshark
│   ├── Switch to Wireshark window
│   ├── See random IPv4 packets flooding
│   ├── Click any packet
│   ├── Expand "Ethernet II" section
│   └── See random source and destination MAC addresses
│
└── STEP 5: Clean Up
    └── Close Wireshark → Stop and Quit without Saving
```

#### KEY FACTS
```
├── macof sends 131,000 packets per minute
├── Default packet size: 60 bytes
├── Part of the "dsniff" tool collection
├── Works on Linux/Unix
└── Floods with RANDOM MAC and IP addresses
```

---

### 🔴 TASK 2: DHCP STARVATION (using Yersinia)

#### WHAT
```
DHCP Starvation = Using up ALL available IP addresses
│
├── WHAT IS DHCP?
│   ├── Service that gives IP addresses to devices automatically
│   ├── When you connect to WiFi → DHCP gives you an IP
│   └── DHCP server has a LIMITED pool of IPs
│
├── WHAT HAPPENS IN THIS ATTACK?
│   ├── Attacker sends THOUSANDS of fake DHCP requests
│   ├── Each request asks for a new IP address
│   ├── DHCP server gives away ALL its IP addresses
│   ├── Pool becomes EMPTY
│   └── Real users CANNOT connect to network
│
└── WHY DO THIS?
    ├── Denial of Service (DoS) → nobody can use network
    └── Attacker can set up fake DHCP server → control all traffic
```

#### HOW - Step by Step
```
Machine Used: Parrot Security (10.10.1.13)
│
├── STEP 1: Open Wireshark
│   ├── Start capturing on eth0
│   └── Leave it running
│
├── STEP 2: Open Terminal
│   ├── sudo su → password: toor
│   ├── cd
│   └── MAXIMIZE the terminal window (important!)
│
├── STEP 3: Launch Yersinia
│   └── yersinia -I
│       └── -I = interactive mode
│
├── STEP 4: Navigate Yersinia
│   ├── Press ANY KEY → removes notification
│   ├── Press 'h' → shows help
│   ├── Press 'q' → exit help
│   ├── Press 'F2' → switch to DHCP mode
│   ├── Press 'x' → show attack options
│   └── Press '1' → START DHCP starvation attack
│
├── STEP 5: Watch the Attack
│   ├── Yersinia floods network with DHCP packets
│   └── Wait a few seconds
│
├── STEP 6: Stop the Attack
│   └── Press 'q' → stops and exits
│
└── STEP 7: Check Wireshark
    ├── See HUGE number of DHCP packets
    ├── Click any DHCP packet
    ├── Expand "Ethernet II" section
    └── See MAC address information
```

#### KEY FACTS
```
├── Default source port: 68 (DHCP client port)
├── Yersinia supports multiple protocols (DHCP, STP, etc.)
├── Interactive mode needs maximized terminal
└── Each fake request uses different MAC address
```

---

## 📘 LAB 2: NETWORK SNIFFING TOOLS

### 🔴 TASK 1: PASSWORD SNIFFING (using Wireshark)

#### WHAT
```
Password Sniffing = Capturing login credentials from network traffic
│
├── WHY IS THIS POSSIBLE?
│   ├── HTTP sends data in PLAIN TEXT (not encrypted)
│   ├── When you type username/password on HTTP site
│   ├── It travels across network as readable text
│   └── Anyone capturing traffic can READ it
│
├── WHAT CAN BE CAPTURED?
│   ├── Usernames
│   ├── Passwords
│   ├── Form data
│   ├── Cookies
│   └── Session information
│
└── WHY HTTPS IS SAFE?
    └── HTTPS encrypts data → looks like random garbage to sniffer
```

#### HOW Part A: Local Password Sniffing - Step by Step
```
Attacker Machine: Windows Server 2019 (10.10.1.19)
Victim Machine: Windows 11 (10.10.1.11)
│
├── ON ATTACKER (Windows Server 2019):
│   │
│   ├── STEP 1: Start Wireshark
│   │   ├── Search "Wireshark" in search bar
│   │   ├── Start capturing on "Ethernet 2"
│   │   └── Leave running
│   │
│   └── (wait for victim to login somewhere)
│
├── ON VICTIM (Windows 11):
│   │
│   ├── STEP 2: Browse to HTTP website
│   │   ├── Open browser (Firefox)
│   │   ├── Go to: http://www.moviescope.com
│   │   └── Login with: sam / test
│   │
│   └── (credentials now traveling on network)
│
└── BACK ON ATTACKER (Windows Server 2019):
    │
    ├── STEP 3: Stop Capture
    │   └── Click red square (stop) in Wireshark
    │
    ├── STEP 4: Save Capture
    │   ├── File → Save As
    │   └── Name: "Password Sniffing"
    │
    ├── STEP 5: Filter for Login Traffic
    │   ├── In filter bar type:
    │   │   └── http.request.method == POST
    │   ├── Click arrow (→) to apply
    │   └── Now shows ONLY login/form submission packets
    │
    ├── STEP 6: Search for Password
    │   ├── Edit → Find Packet
    │   ├── Change "Display filter" to "String"
    │   ├── Change "Narrow & Wide" to "Narrow (UTF-8 / ASCII)"
    │   ├── Change "Packet list" to "Packet details"
    │   ├── Type: pwd
    │   └── Click Find
    │
    └── STEP 7: Read the Password
        ├── Wireshark highlights the matching packet
        ├── Expand "HTML Form URL Encoded" section
        └── SEE username and password in PLAIN TEXT!
```

#### HOW Part B: Remote Interface Sniffing - Step by Step
```
PURPOSE: Capture traffic on a REMOTE machine
│
├── STEP 1: Set Up Remote Machine (Windows 11)
│   │
│   ├── From Windows Server 2019:
│   │   ├── Open Remote Desktop Connection
│   │   ├── Connect to: 10.10.1.11
│   │   ├── Username: Jason
│   │   ├── Password: qwerty
│   │   └── Click Connect → Yes
│   │
│   ├── On Remote Windows 11:
│   │   ├── Control Panel → System and Security → Windows Tools
│   │   ├── Double-click Services
│   │   ├── Find: "Remote Packet Capture Protocol v.0"
│   │   ├── Right-click → Start
│   │   └── Status changes to "Running"
│   │
│   └── Close Remote Desktop Connection
│
├── STEP 2: Connect Wireshark to Remote Machine
│   │
│   ├── Open Wireshark on Windows Server 2019
│   ├── Click Capture Options icon
│   ├── Click "Manage Interfaces"
│   ├── Click "Remote Interfaces" tab
│   ├── Click (+) to add remote host
│   │   ├── Host: 10.10.1.11
│   │   ├── Port: 2002
│   │   ├── Authentication: Password
│   │   ├── Username: Jason
│   │   └── Password: qwerty
│   ├── Click OK → OK
│   └── Click Start
│
├── STEP 3: Generate Traffic on Victim
│   │
│   ├── Switch to Windows 11
│   ├── Login as Jason / qwerty
│   ├── Open browser
│   └── Browse to: http://www.goodshopping.com
│
└── STEP 4: See Results
    ├── Switch to Windows Server 2019
    ├── Wireshark shows captured traffic from remote machine
    └── Stop capture when done
```

#### KEY FACTS
```
├── HTTP POST filter: http.request.method == POST
├── Remote capture port: 2002
├── HTTP is PLAIN TEXT → easy to sniff
├── HTTPS is ENCRYPTED → cannot read content
└── POST method carries form data (logins)
```

---

## 📘 LAB 3: DETECT NETWORK SNIFFING

### 🔴 TASK 1: DETECT ARP POISONING (using Wireshark)

#### WHAT IS ARP POISONING
```
ARP = Address Resolution Protocol
│
├── NORMAL ARP:
│   ├── Computer asks: "Who has IP 10.10.1.11?"
│   ├── Target responds: "That's me! My MAC is AA:BB:CC:DD:EE:FF"
│   └── Computer saves this in ARP cache (memory)
│
├── ARP POISONING:
│   ├── Attacker says: "I am 10.10.1.11! My MAC is [ATTACKER MAC]"
│   ├── Victim believes the LIE
│   ├── Victim sends traffic to ATTACKER instead of real destination
│   └── Attacker is now in the MIDDLE (Man-in-the-Middle)
│
└── RESULT:
    ├── Attacker sees ALL traffic between two victims
    ├── Can steal passwords
    ├── Can modify data
    └── Can block communication
```

#### HOW - PERFORM ARP POISONING (to understand detection)
```
Machine: Windows Server 2019 (10.10.1.19)
Tool: Cain & Abel
│
├── STEP 1: Configure Cain & Abel
│   ├── Search "cain" → launch
│   ├── Click Configure menu
│   ├── Select correct network adapter
│   └── Click OK
│
├── STEP 2: Start Sniffing
│   ├── Click Start/Stop Sniffer icon (play button)
│   └── Click OK on warning
│
├── STEP 3: Scan Network
│   ├── Click Sniffer tab
│   ├── Click (+) icon
│   ├── Select "All hosts in my subnet"
│   ├── Check "All Tests"
│   ├── Click OK
│   └── See list of all active IPs and MACs
│
├── STEP 4: Set Up ARP Poisoning
│   ├── Click APR tab (bottom of window)
│   ├── Click in top section of right pane
│   ├── Click (+) icon
│   ├── Left side: Select 10.10.1.11 (Windows 11)
│   ├── Right side: Select 10.10.1.13 (Parrot Security)
│   └── Click OK
│
├── STEP 5: Start Poisoning
│   ├── Select the created target entry
│   ├── Click Start/Stop APR icon
│   └── Status changes to "Poisoning"
│
└── STEP 6: Generate Traffic Between Victims
    ├── Switch to Parrot Security
    ├── Open Terminal
    ├── sudo su (password: toor)
    ├── cd
    └── hping3 10.10.1.11 -c 100000
        ├── Sends 100,000 packets to Windows 11
        └── Leave running
```

#### HOW - DETECT ARP POISONING
```
Machine: Windows Server 2019 (10.10.1.19)
Tool: Wireshark
│
├── STEP 1: Configure Wireshark for ARP Detection
│   ├── Open Wireshark
│   ├── Edit → Preferences
│   ├── Expand Protocols
│   ├── Find ARP/RARP
│   ├── CHECK: "Detect ARP request storms"
│   ├── CHECK: "Detect duplicate IP address configuration"
│   └── Click OK
│
├── STEP 2: Capture Traffic
│   ├── Double-click "Ethernet 2"
│   ├── Wireshark captures traffic
│   ├── Wait for packets to accumulate
│   └── Click Stop (red square)
│
├── STEP 3: Analyze for ARP Poisoning
│   ├── Click Analyze → Expert Information
│   ├── Look at Warning section (YELLOW)
│   ├── Expand: "Duplicate IP address configured (10.10.1.11)"
│   └── This runs on ARP/RARP protocol
│
└── STEP 4: Read the Evidence
    ├── Click any warning packet
    ├── See packet details below
    ├── YELLOW highlighted = Duplicate IP detected
    ├── Same IP appears with DIFFERENT MAC addresses
    └── THIS MEANS: Someone is doing ARP poisoning!
```

#### KEY DETECTION SIGNS
```
HOW TO KNOW ARP POISONING IS HAPPENING:
│
├── 🟡 Yellow warnings in Expert Information
├── 🟡 "Duplicate IP address configured" messages
├── 🟡 Same IP address with multiple MAC addresses
├── 🟡 Unusual amount of ARP traffic
├── 🟡 Severity level: WARNING
│
└── WHAT TO DO:
    ├── Block suspicious MAC addresses
    ├── Use static ARP entries
    ├── Enable Dynamic ARP Inspection (DAI)
    └── Use encrypted protocols (HTTPS, SSH)
```

---

### 🔴 TASK 2: DETECT PROMISCUOUS MODE (using Nmap)

#### WHAT IS PROMISCUOUS MODE
```
NORMAL MODE:
├── Network card only captures packets meant for YOUR computer
└── Ignores everyone else's traffic

PROMISCUOUS MODE:
├── Network card captures ALL packets on the network
├── Even packets NOT meant for your computer
├── Required for sniffing
└── Sign that someone might be sniffing
```

#### HOW - Step by Step
```
Machine: Ubuntu
│
├── STEP 1: Open Terminal
│   ├── sudo su
│   └── Password: toor
│
├── STEP 2: Run Nmap Detection Script
│   │
│   └── nmap --script=sniffer-detect 10.10.1.19
│       ├── nmap = scanning tool
│       ├── --script=sniffer-detect = special detection script
│       └── 10.10.1.19 = target to check
│
├── STEP 3: Read Results
│   │
│   ├── IF SNIFFING DETECTED:
│   │   └── Shows: "Likely in promiscuous mode"
│   │       └── MEANS: That machine is sniffing traffic!
│   │
│   └── IF NOT DETECTED:
│       └── No promiscuous mode message
│
└── STEP 4: You Can Also Scan a Range
    └── nmap --script=sniffer-detect 10.10.1.0/24
        └── Checks ALL machines on the network
```

#### KEY FACTS
```
├── Script name: sniffer-detect
├── Works on local Ethernet networks
├── Sends specially crafted packets
├── Checks if machine responds to packets not addressed to it
└── If yes → machine is in promiscuous mode → likely sniffing
```

---

## 📋 ALL COMMANDS IN ONE PLACE

### Linux Commands (Parrot Security / Ubuntu)
```bash
# Become root
sudo su
# Password: toor

# Navigate to root
cd

# ---- LAB 1 ----

# MAC Flooding
macof -i eth0 -n 10              # Flood with 10 packets
macof -i eth0 -d 10.10.1.11      # Target specific machine

# DHCP Starvation
yersinia -I                       # Open interactive mode
# F2 → DHCP mode
# x  → attack options
# 1  → start starvation

# ---- LAB 3 ----

# Generate traffic for testing
hping3 10.10.1.11 -c 100000      # Send 100K packets

# Detect promiscuous mode
nmap --script=sniffer-detect 10.10.1.19
```

### Wireshark Filters
```
http.request.method == POST       # Find login attempts
arp                               # Show only ARP packets
dhcp                              # Show only DHCP packets
ip.addr == 10.10.1.11            # Traffic to/from specific IP
eth.addr == AA:BB:CC:DD:EE:FF    # Traffic to/from specific MAC
```

### Wireshark Shortcuts
```
Ctrl+E    → Start/Stop capture
Ctrl+S    → Save capture
Ctrl+F    → Find packet
Ctrl+G    → Go to packet number
```

---

## ❓ ANSWERS TO ALL QUESTIONS

```
Q 8.1.1.1 → Default size of IP packets macof uses?
ANSWER: 60 bytes

Q 8.1.2.1 → Default source port Yersinia uses in DHCP mode?
ANSWER: 68

Q 8.2.1.1 → Wireshark filter for HTTP POST traffic?
ANSWER: http.request.method == POST

Q 8.3.1.1 → Severity level of ARP packets in Expert Information?
ANSWER: Warning

Q 8.3.1.2 → Nmap script to detect promiscuous mode?
ANSWER: sniffer-detect
```

---

## 🧩 HOW IT ALL CONNECTS

```
ATTACKER JOURNEY:
│
├── STEP 1: GET ACCESS TO NETWORK
│   └── Connect to the same network as target
│
├── STEP 2: BREAK THE SWITCH (Active Sniffing)
│   ├── MAC Flooding (macof) → switch becomes hub
│   ├── DHCP Starvation (Yersinia) → deny network access
│   └── ARP Poisoning (Cain & Abel) → become man-in-middle
│
├── STEP 3: CAPTURE TRAFFIC (Sniffing)
│   ├── Wireshark → capture all packets
│   ├── Filter for interesting data
│   └── Find passwords and sensitive info
│
└── STEP 4: USE STOLEN DATA
    ├── Login as victim
    ├── Access sensitive systems
    └── Further attacks

DEFENDER JOURNEY:
│
├── STEP 1: MONITOR NETWORK
│   └── Run Wireshark with ARP detection enabled
│
├── STEP 2: DETECT ATTACKS
│   ├── Look for duplicate IPs (ARP poisoning)
│   ├── Look for unusual DHCP traffic
│   └── Scan for promiscuous mode (Nmap)
│
└── STEP 3: DEFEND
    ├── Use encrypted protocols (HTTPS, SSH)
    ├── Enable port security on switches
    ├── Use static ARP entries
    └── Monitor network continuously
```

---

## 🔑 REMEMBER THESE FOREVER

```
1. SWITCHES are safer than HUBS but NOT unbreakable
2. MAC FLOODING makes switch act like hub
3. ARP POISONING puts attacker in the middle
4. DHCP STARVATION denies network access
5. HTTP is PLAIN TEXT → always sniffable
6. HTTPS is ENCRYPTED → safe from sniffing
7. WIRESHARK is the #1 tool for both attack and defense
8. PROMISCUOUS MODE = someone is likely sniffing
9. DUPLICATE IPs = ARP poisoning detected
10. ALWAYS use encryption to protect sensitive data
```