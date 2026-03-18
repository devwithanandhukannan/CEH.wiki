# IoT AND OT HACKING - ULTIMATE MIND MAP CHEATSHEET

---

## 🌳 THE BIG PICTURE

```
IoT AND OT HACKING
│
├── WHAT IS IoT?
│   ├── Internet of Things
│   ├── Physical devices connected to the Internet
│   ├── Smart homes, cameras, thermostats, medical devices
│   ├── Sensors, actuators, embedded systems
│   └── Billions of devices worldwide
│
├── WHAT IS OT?
│   ├── Operational Technology
│   ├── Hardware/software that controls physical processes
│   ├── SCADA systems (Supervisory Control and Data Acquisition)
│   ├── Industrial Control Systems (ICS)
│   ├── Power plants, water treatment, manufacturing
│   └── Critical infrastructure
│
├── WHY THEY ARE TARGETS:
│   ├── Lack basic security
│   ├── Default credentials often unchanged
│   ├── No encryption
│   ├── No authentication mechanisms
│   ├── No lock-out for failed logins
│   ├── Rarely updated/patched
│   ├── Physical security often poor
│   └── Users assume they're "too small to hack"
│
├── WHAT ATTACKERS CAN DO:
│   ├── Spy on users via cameras
│   ├── Steal health records
│   ├── Install ransomware
│   ├── Monitor activities
│   ├── Build botnets for DDoS
│   ├── Gain access to homes
│   ├── Manipulate industrial processes
│   ├── Cause physical damage
│   └── Commit fraud
│
├── COMMON IoT PROTOCOLS:
│   ├── MQTT (Message Queuing Telemetry Transport)
│   ├── ModBus (industrial)
│   ├── ZigBee (smart home)
│   ├── BLE (Bluetooth Low Energy)
│   ├── CAN (Controller Area Network - vehicles)
│   ├── 5G
│   └── IPv6LoWPAN
│
└── IoT HACKING PHASES:
    ├── 1. Information Gathering
    ├── 2. Vulnerability Scanning
    ├── 3. Launch Attacks
    ├── 4. Gain Remote Access
    └── 5. Maintain Access
```

---

## 🖥️ LAB ENVIRONMENT MAP

```
NETWORK: 10.10.1.0/24
│
├── 🟩 Windows 11 (10.10.1.11)
│   ├── Login: Admin / Pa$$w0rd
│   ├── Role: Footprinting machine
│   ├── Tools: Browser (Shodan, Google, Whois)
│   └── Used in: Lab 1
│
├── 🟦 Windows Server 2019 (10.10.1.19)
│   ├── Login: Administrator / Pa$$w0rd
│   ├── Role: MQTT BROKER (server)
│   ├── Tools: Bevywise MQTTRoute
│   ├── Broker port: 1883 (TCP), Web: 8080
│   └── Used in: Lab 2
│
├── 🟪 Windows Server 2022 (10.10.1.22)
│   ├── Login: Administrator / Pa$$w0rd
│   ├── Role: IoT SIMULATOR (client)
│   ├── Tools: Bevywise IoT Simulator, Wireshark
│   ├── Simulator web: http://127.0.0.1:9000
│   └── Used in: Lab 2
│
└── 🟨 Ubuntu (10.10.1.9)
    ├── Login: Ubuntu / toor
    ├── Role: CAN protocol simulation
    ├── Tools: ICSim, can-utils, cansniffer, candump, canplayer
    └── Used in: Lab 3
```

---

## 📘 LAB 1: FOOTPRINTING IoT/OT DEVICES

### WHAT IS IoT FOOTPRINTING
```
IoT FOOTPRINTING:
│
├── WHAT? → Gathering info about IoT/OT devices and protocols
├── WHY?  → Find targets, understand their vulnerabilities
│
├── INFORMATION TO GATHER:
│   ├── IP addresses of IoT devices
│   ├── Protocols used (MQTT, ModBus, etc.)
│   ├── Open ports
│   ├── Device type and manufacturer
│   ├── Geolocation
│   ├── Manufacturing/serial numbers
│   ├── FCC ID information
│   └── Banner information
│
└── TOOLS USED:
    ├── Whois Lookup → Domain/organization info
    ├── Google Dorking → Find exposed SCADA/IoT systems
    └── Shodan → Search engine for Internet-connected devices
```

---

### 🔴 TASK 1: GATHER INFO USING ONLINE TOOLS

#### METHOD 1: WHOIS LOOKUP
```
WHOIS LOOKUP:
│
├── WHAT? → Find domain registration and ownership info
├── URL → https://www.whois.com/whois
│
├── HOW:
│   ├── Go to whois.com
│   ├── Search: www.oasis-open.org
│   │   (Organization that published MQTT v5.0 standard)
│   └── Click SEARCH
│
└── RESULTS:
    ├── Domain Information
    ├── Registrant Contact
    ├── Raw Whois Data
    └── Helps track protocol modifications/versions
```

#### METHOD 2: GOOGLE DORKING
```
GOOGLE DORKING FOR SCADA/IoT:
│
├── WHAT? → Using advanced Google searches to find exposed systems
├── RESOURCE → https://www.exploit-db.com/google-hacking-database
│
├── HOW:
│   ├── Go to exploit-db.com/google-hacking-database
│   ├── Search: SCADA
│   ├── Find relevant Google dorks
│   │
│   ├── USE DORK IN GOOGLE:
│   │   ├── "login" intitle:"scada login"
│   │   │   → Finds SCADA login pages
│   │   │
│   │   └── intitle:"index of" scada
│   │       → Finds exposed SCADA directories
│   │
│   └── Click on results to find exposed systems
│       └── Example: SEAMTEC SCADA login page found!
│
└── DANGER: Real SCADA systems are exposed to the Internet!
```

#### METHOD 3: SHODAN
```
SHODAN SEARCH ENGINE:
│
├── WHAT? → Search engine for Internet-connected devices
├── URL → https://account.shodan.io/login
├── PURPOSE → Find IoT/OT devices exposed to Internet
│
├── HOW:
│   ├── Login to Shodan account
│   ├── Search: port:1883
│   │   (1883 = default MQTT port)
│   ├── Results show all devices with MQTT enabled
│   ├── Click any IP for detailed info
│   └── See: Ports, Services, Hostnames, ASN
│
├── USEFUL SHODAN FILTERS:
│   │
│   ├── MQTT devices:
│   │   └── port:1883
│   │
│   ├── Modbus ICS/SCADA:
│   │   └── port:502
│   │
│   ├── Specific manufacturer:
│   │   └── "Schneider Electric"
│   │
│   └── By country:
│       └── SCADA Country:"US"
│
└── FINDS:
    ├── Water treatment plants
    ├── Nuclear power plant systems
    ├── HVAC systems
    ├── Electrical transmission systems
    ├── Home heating systems
    └── Many more!
```

#### ALL FOOTPRINTING STEPS
```
Machine: Windows 11 (10.10.1.11)
│
├── STEP 1: Whois Lookup
│   ├── Go to: https://www.whois.com/whois
│   ├── Search: www.oasis-open.org
│   └── Note domain info, registrant, etc.
│
├── STEP 2: Google Dorking
│   ├── Go to: https://www.exploit-db.com/google-hacking-database
│   ├── Search: SCADA
│   ├── Copy dorks
│   ├── Go to: https://www.google.com
│   ├── Search: "login" intitle:"scada login"
│   └── Find exposed SCADA login pages
│
└── STEP 3: Shodan
    ├── Go to: https://account.shodan.io/login
    ├── Login to account
    ├── Search: port:1883
    ├── Browse results
    ├── Click on IPs for details
    └── Note: Ports, Services, Hostnames
```

---

## 📘 LAB 2: CAPTURE AND ANALYZE IoT TRAFFIC

### WHAT IS MQTT
```
MQTT (Message Queuing Telemetry Transport):
│
├── WHAT? → Lightweight messaging protocol for IoT
├── TYPE → Publish/Subscribe model
├── WHY? → Designed for low-bandwidth, low-power devices
├── PORT → 1883 (TCP), 8883 (TLS encrypted)
│
├── HOW IT WORKS:
│   │
│   ├── BROKER (Server)
│   │   ├── Central hub that receives and distributes messages
│   │   ├── Manages all connections
│   │   └── Routes messages based on TOPICS
│   │
│   ├── CLIENT (Device/Publisher)
│   │   ├── Connects to broker
│   │   ├── Publishes messages to topics
│   │   └── Can also subscribe to topics
│   │
│   └── SUBSCRIBER
│       ├── Connects to broker
│       ├── Subscribes to topics of interest
│       └── Receives messages when published
│
├── SIMPLE ANALOGY:
│   ├── BROKER = Post office
│   ├── PUBLISHER = Person mailing a letter
│   ├── TOPIC = Address on the letter
│   └── SUBSCRIBER = Person waiting for mail at that address
│
└── MQTT MESSAGE TYPES:
    ├── CONNECT → Client connects to broker
    ├── PUBLISH → Client sends a message
    ├── SUBSCRIBE → Client subscribes to topic
    ├── PUBACK → Publish Acknowledgment
    ├── PUBREC → Publish Received
    ├── PUBREL → Publish Release
    ├── PUBCOMP → Publish Complete
    ├── PINGREQ → Ping Request (keep alive)
    └── PINGRESP → Ping Response
```

### 🔴 TASK 1: CAPTURE IoT TRAFFIC USING WIRESHARK

#### WHAT WE ARE DOING
```
SETUP:
│
├── Windows Server 2019 (10.10.1.19) = MQTT BROKER
│   └── Receives and routes all IoT messages
│
├── Windows Server 2022 (10.10.1.22) = IoT SIMULATOR
│   └── Simulates IoT devices that send/receive messages
│
└── WIRESHARK on Windows Server 2022
    └── Captures all MQTT traffic between simulator and broker
```

#### HOW - Step by Step
```
PHASE 1: INSTALL MQTT BROKER (Windows Server 2019)
│
├── STEP 1: Navigate to installer
│   └── Z:\CEHv13 Module 18 IoT and OT Hacking\
│       Bevywise IoT Simulator\Bevywise_MQTTRoute_4.exe
│
├── STEP 2: Install
│   ├── Accept agreement → Next through wizard
│   ├── Click Finish (ensure Launch MQTTRoute checked)
│   └── Command prompt appears
│
├── STEP 3: Verify
│   └── See: TCP port 1883 in use
│
└── Leave MQTT broker running!


PHASE 2: INSTALL IoT SIMULATOR (Windows Server 2022)
│
├── STEP 1: Navigate to installer
│   └── Z:\CEHv13 Module 18 IoT and OT Hacking\
│       Bevywise IoT Simulator\Bevywise_IoTSimulator_3.exe
│
├── STEP 2: Install
│   ├── Accept agreement → follow wizard
│   └── Restart computer if prompted
│
├── STEP 3: Launch simulator
│   ├── Navigate to: C:\Bevywise\IotSimulator\bin
│   ├── Double-click: runsimulator.bat
│   └── Opens in browser: http://127.0.0.1:9000
│
└── Default network: HEALTH_CARE (with sample devices)


PHASE 3: CREATE IoT NETWORK AND DEVICES
│
├── STEP 1: Create new network
│   ├── Click menu icon → +New Network
│   ├── Name: CEH_FINANCE_NETWORK
│   ├── Add description
│   └── Click Create
│
├── STEP 2: Configure Broker connection
│   ├── Broker IP Address: 10.10.1.19
│   │   (Windows Server 2019 where broker runs)
│   ├── Leave other settings default
│   ├── Click Save
│   └── Click Yes to proceed
│
├── STEP 3: Add IoT device
│   ├── Click "Add blank Device"
│   ├── Device name: Temperature_Sensor
│   ├── Device ID: TS1
│   ├── Add description
│   └── Click Save
│
├── STEP 4: Start the network
│   ├── Click Start Network icon (red circle)
│   └── Icon turns GREEN = connected to broker!
│
└── STEP 5: Create Subscribe command
    ├── Click Plus icon → "Subscribe to Command"
    ├── Subscribe on: On start
    ├── Topic: High_Tempe
    ├── QoS: 1 Atleast once
    └── Click Save


PHASE 4: START WIRESHARK (Windows Server 2022)
│
├── STEP 1: Launch Wireshark
│   ├── Search "wireshark"
│   ├── Select Ethernet interface (10.10.1.22)
│   └── Start capture
│
└── Leave Wireshark capturing...


PHASE 5: SEND COMMAND FROM BROKER (Windows Server 2019)
│
├── STEP 1: Open broker web interface
│   ├── Open browser → http://localhost:8080
│   ├── Login: admin / admin
│   └── See TS1 under Recent Connections
│
├── STEP 2: Navigate to device
│   ├── Go to Devices menu
│   └── Click on TS1
│
└── STEP 3: Send command
    ├── Topic: High_Tempe
    ├── Message: "Alert for High Temperature"
    └── Click Submit


PHASE 6: VERIFY AND ANALYZE
│
├── ON IoT SIMULATOR (Windows Server 2022):
│   ├── Expand Temperature_Sensor → Device Log
│   └── See: "Alert for High Temperature" message
│
└── ON WIRESHARK (Windows Server 2022):
    │
    ├── STEP 1: Filter MQTT traffic
    │   └── Type: mqtt in filter bar → Enter
    │
    ├── STEP 2: Analyze Publish Message packet
    │   ├── Expand: Transmission Control Protocol
    │   ├── Expand: MQ Telemetry Transport Protocol
    │   ├── Expand: Header Flags
    │   └── See: Topic, Message, Msg Len, QoS, etc.
    │
    ├── STEP 3: Analyze Publish Release (PUBREL)
    │   └── Response to Publish Received (PUBREC)
    │
    ├── STEP 4: Analyze Publish Complete (PUBCOMP)
    │   └── Response to Publish Release (PUBREL)
    │
    ├── STEP 5: Analyze Publish Received (PUBREC)
    │   └── Contains Message Type, Msg Len, Message ID
    │
    └── STEP 6: Also check
        ├── Ping Request packets
        ├── Ping Response packets
        └── Publish Ack packets
```

#### MQTT MESSAGE FLOW VISUAL
```
IoT SIMULATOR (10.10.1.22)     MQTT BROKER (10.10.1.19)
(Temperature_Sensor TS1)        (Bevywise MQTTRoute)
│                                │
├── CONNECT ────────────────────→│ (establish connection)
│   ◄── CONNACK ─────────────────┤ (connection acknowledged)
│                                │
├── SUBSCRIBE (High_Tempe) ─────→│ (subscribe to topic)
│   ◄── SUBACK ──────────────────┤ (subscription confirmed)
│                                │
│                                ├── PUBLISH (Alert message)
│   ◄── Publish Message ─────────┤ (broker sends to device)
├── PUBREC ─────────────────────→│ (publish received)
│   ◄── PUBREL ──────────────────┤ (publish release)
├── PUBCOMP ────────────────────→│ (publish complete)
│                                │
├── PINGREQ ────────────────────→│ (keep alive)
│   ◄── PINGRESP ────────────────┤ (still connected)
│                                │
│        WIRESHARK               │
│        CAPTURES ALL            │
│        THIS TRAFFIC!           │
│                                │
```

#### MQTT PACKET DETAILS IN WIRESHARK
```
PUBLISH MESSAGE PACKET:
│
├── Header Flags
│   ├── MQTT Control Packet Type: Publish Message
│   ├── DUP flag: 0 (first attempt) or 1 (retry)
│   ├── QoS: Quality of Service level
│   └── Retain: 1 = server stores message
│
├── Topic Name: High_Tempe
├── Topic Length: [number]
├── Message: "Alert for High Temperature"
├── Msg Len: [number]
└── Payload: actual data
```

---

## 📘 LAB 3: PERFORM IoT ATTACKS

### 🔴 TASK 1: REPLAY ATTACK ON CAN PROTOCOL

#### WHAT IS CAN PROTOCOL
```
CAN (Controller Area Network):
│
├── WHAT? → Communication protocol for microcontrollers
├── WHERE? → Primarily in VEHICLES (automotive industry)
├── PURPOSE → Connect engine controls, brakes, infotainment
│
├── HOW IT WORKS:
│   ├── Message-based protocol (no central computer)
│   ├── All devices on same bus can see all messages
│   ├── Reliable even in noisy environments
│   └── Simple and efficient
│
├── IN VEHICLES:
│   ├── Engine Control Unit (ECU)
│   ├── Brake system (ABS)
│   ├── Airbag system
│   ├── Dashboard/instrument cluster
│   ├── Door locks
│   ├── Windows
│   └── Infotainment system
│
└── VULNERABILITY:
    ├── NO authentication
    ├── NO encryption
    ├── Any device on the bus can send ANY message
    └── Easy to sniff and replay traffic
```

#### WHAT IS A REPLAY ATTACK
```
REPLAY ATTACK:
│
├── WHAT? → Capture legitimate traffic, then replay it later
├── HOW? → Record commands → Play them back
│
├── EXAMPLE WITH CARS:
│   ├── STEP 1: Victim unlocks car doors
│   ├── STEP 2: Attacker RECORDS the CAN messages
│   ├── STEP 3: Later, attacker REPLAYS the messages
│   ├── STEP 4: Car doors unlock again!
│   └── Attacker didn't need a key!
│
└── SIMPLE ANALOGY:
    ├── Like recording someone saying "Open Sesame"
    ├── Then playing the recording at the cave
    └── Cave opens because it heard the right words
```

#### WHAT IS ICSim
```
ICSim (Instrument Cluster Simulator):
│
├── WHAT? → Simulates a car's instrument cluster
├── PURPOSE → Practice CAN bus hacking safely
├── SHOWS → Speedometer, turn signals, door locks
│
├── COMPONENTS:
│   ├── icsim → The instrument cluster display
│   ├── controls → The control panel (steering, doors, etc.)
│   ├── vcan0 → Virtual CAN interface (software-based)
│   └── can-utils → Tools for CAN bus interaction
│
└── CONTROLS:
    ├── Up Arrow → Accelerate
    ├── Left/Right Arrow → Turn signals
    ├── Right Shift + A → Unlock front left door
    ├── Right Shift + B → Unlock front right door
    ├── Right Shift + X → Unlock rear left door
    ├── Right Shift + Y → Unlock rear right door
    ├── Hold Right Shift + Tap Left Shift → Lock all doors
    └── Hold Left Shift + Tap Right Shift → Unlock all doors
```

#### HOW - Step by Step
```
Machine: Ubuntu (10.10.1.9)
│
├── PHASE 1: SET UP VIRTUAL CAN INTERFACE
│   │
│   ├── STEP 1: Open Terminal, become root
│   │   ├── sudo su
│   │   └── Password: toor
│   │
│   ├── STEP 2: Load CAN kernel modules
│   │   ├── sudo modprobe can
│   │   └── sudo modprobe vcan
│   │
│   ├── STEP 3: Create virtual CAN interface
│   │   └── sudo ip link add dev vcan0 type vcan
│   │
│   ├── STEP 4: Bring interface up
│   │   └── sudo ip link set up vcan0
│   │
│   └── STEP 5: Verify
│       ├── ifconfig
│       └── See vcan0 interface = SUCCESS!
│
│
├── PHASE 2: START THE SIMULATOR
│   │
│   ├── STEP 1: Set permissions
│   │   └── chmod -R 777 ICSim
│   │
│   ├── STEP 2: Navigate and build
│   │   ├── cd ICSim
│   │   └── make
│   │       (Creates executable files)
│   │
│   ├── STEP 3: Start IC Simulator
│   │   └── ./icsim vcan0
│   │       → Shows instrument cluster display
│   │
│   └── STEP 4: Start Control Panel (NEW terminal tab)
│       ├── sudo su (password: toor)
│       ├── cd ICSim/
│       └── ./controls vcan0
│           → Shows control panel
│
│
├── PHASE 3: SNIFF AND CAPTURE TRAFFIC
│   │
│   ├── STEP 1: Start CAN sniffer (NEW terminal tab)
│   │   ├── sudo su (password: toor)
│   │   ├── cd ICSim/
│   │   └── cansniffer -c vcan0
│   │       └── -c = colorize output
│   │       → Shows live CAN traffic
│   │
│   └── STEP 2: Start CAN dump/logging (NEW terminal tab)
│       ├── sudo su (password: toor)
│       ├── cd ICSim/
│       └── candump -l vcan0
│           └── -l = log to file
│           → Creates .log file with all CAN messages
│
│
├── PHASE 4: GENERATE TRAFFIC
│   │
│   ├── STEP 1: Click on ICSim/Controls window
│   │
│   ├── STEP 2: Perform actions:
│   │   ├── Up Arrow → Accelerate (speedometer moves)
│   │   ├── Left Arrow → Left turn signal
│   │   ├── Right Arrow → Right turn signal
│   │   ├── Right Shift + A → Unlock front left door
│   │   ├── Right Shift + B → Unlock front right door
│   │   ├── Hold Left Shift + Tap Right Shift → Unlock all
│   │   └── Hold Right Shift + Tap Left Shift → Lock all
│   │
│   └── STEP 3: Stop logging
│       └── Press Ctrl+C in the candump terminal
│
│
├── PHASE 5: VERIFY LOG FILE
│   │
│   ├── Run: ls
│   └── See: candump-2024-xx-xx_xxxxxx.log
│       (Filename includes date and time)
│
│
└── PHASE 6: PERFORM REPLAY ATTACK
    │
    ├── STEP 1: Replay the captured log
    │   └── canplayer -I candump-2024-xx-xx_xxxxxx.log
    │       └── -I = input file
    │
    └── STEP 2: Watch the simulator
        ├── ICSim shows same movements as when recorded!
        ├── Speedometer moves
        ├── Turn signals blink
        ├── Doors unlock/lock
        └── ALL WITHOUT touching the controls!
        
        REPLAY ATTACK SUCCESSFUL!
```

#### REPLAY ATTACK FLOW VISUAL
```
PHASE 1: NORMAL OPERATION (Recording)

CONTROLS                    CAN BUS (vcan0)              ICSim DISPLAY
│                              │                            │
├── Accelerate ──────────→    │                            │
│                              ├── CAN message ────────→   │ Speed goes up
├── Turn left ───────────→    │                            │
│                              ├── CAN message ────────→   │ Left signal on
├── Unlock doors ────────→    │                            │
│                              ├── CAN message ────────→   │ Doors open
│                              │                            │
│   candump -l vcan0           │                            │
│   RECORDING ALL MESSAGES     │                            │
│   → candump-xxxx.log        │                            │


PHASE 2: REPLAY ATTACK

canplayer -I log file         CAN BUS (vcan0)              ICSim DISPLAY
│                              │                            │
├── Replay accelerate ───→    │                            │
│                              ├── Same CAN message ──→    │ Speed goes up!
├── Replay turn left ────→    │                            │
│                              ├── Same CAN message ──→    │ Left signal!
├── Replay unlock ───────→    │                            │
│                              ├── Same CAN message ──→    │ Doors open!
│                              │                            │
└── NO controls touched!       │                            │
    Just replayed old          │                            │
    messages!                  │                            │
```

#### ALL CAN COMMANDS
```bash
# === SETUP VIRTUAL CAN ===
sudo modprobe can
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0
ifconfig    # verify vcan0 exists

# === BUILD SIMULATOR ===
chmod -R 777 ICSim
cd ICSim
make

# === RUN SIMULATOR ===
./icsim vcan0           # Start instrument cluster
./controls vcan0         # Start control panel (new terminal)

# === SNIFF TRAFFIC ===
cansniffer -c vcan0      # Live CAN sniffer (new terminal)
candump -l vcan0         # Log all CAN messages (new terminal)

# === REPLAY ATTACK ===
canplayer -I candump-xxxx.log    # Replay captured messages
```

#### ICSim KEYBOARD CONTROLS
```
FUNCTION                    │ KEY
────────────────────────────┼─────────────────────────
Accelerate                  │ Up Arrow
Left turn signal            │ Left Arrow
Right turn signal           │ Right Arrow
Unlock rear left door       │ Right Shift + X
Unlock rear right door      │ Right Shift + Y
Unlock front left door      │ Right Shift + A
Unlock front right door     │ Right Shift + B
Lock ALL doors              │ Hold Right Shift + Tap Left Shift
Unlock ALL doors            │ Hold Left Shift + Tap Right Shift
```

---

## ❓ ANSWERS TO ALL QUESTIONS

```
Q 18.1.1.1 → Port number for MQTT in Shodan search?
ANSWER: 1883

Q 18.2.1.1 → Default TCP port for MQTT Broker?
ANSWER: 1883

Q 18.2.1.2 → Default WebSocket port for IoT Simulator?
ANSWER: 10443

Q 18.3.1.1 → Interface used while sniffing CAN traffic?
ANSWER: vcan0
```

---

## 🧩 HOW ALL LABS CONNECT

```
COMPLETE IoT/OT HACKING PROCESS:
│
├── LAB 1: FOOTPRINTING (Information Gathering)
│   ├── Whois → Organization info about protocols
│   ├── Google Dorking → Find exposed SCADA/IoT systems
│   ├── Shodan → Search for IoT devices by port/protocol
│   └── LESSON: Thousands of IoT/OT devices are exposed online
│
├── LAB 2: TRAFFIC ANALYSIS (Understanding Communication)
│   ├── Set up MQTT broker and IoT simulator
│   ├── Create virtual IoT network and devices
│   ├── Capture MQTT traffic with Wireshark
│   ├── Analyze message types and content
│   └── LESSON: IoT protocols transmit data in readable format
│
└── LAB 3: ATTACKS (Exploitation)
    ├── Set up virtual CAN bus
    ├── Simulate vehicle instrument cluster
    ├── Capture CAN bus traffic
    ├── Replay attack to control vehicle functions
    └── LESSON: No authentication = easy replay attacks

PROGRESSION:
Find Devices → Analyze Traffic → Exploit Vulnerabilities
```

---

## 🛡️ DEFENSE CHEATSHEET

```
HOW TO PROTECT IoT/OT DEVICES:
│
├── DEVICE SECURITY:
│   ├── Change default credentials
│   ├── Enable strong authentication
│   ├── Keep firmware updated
│   ├── Disable unnecessary services
│   ├── Use encrypted protocols (MQTTS, TLS)
│   └── Implement secure boot
│
├── NETWORK SECURITY:
│   ├── Segment IoT devices on separate network
│   ├── Use firewalls between IoT and main network
│   ├── Monitor traffic for anomalies
│   ├── Use VPN for remote access
│   └── Disable remote access when not needed
│
├── CAN BUS SECURITY:
│   ├── Implement message authentication
│   ├── Use encryption for sensitive messages
│   ├── Intrusion Detection System for CAN
│   ├── Message filtering/firewalling
│   └── Anomaly detection
│
├── MQTT SECURITY:
│   ├── Use MQTT over TLS (port 8883)
│   ├── Enable broker authentication
│   ├── Use access control lists (ACL)
│   ├── Implement client certificates
│   └── Monitor for unauthorized connections
│
└── GENERAL:
    ├── Regular security audits
    ├── Vulnerability scanning
    ├── Incident response plan
    ├── Don't expose devices to Internet
    └── Security awareness training
```

---

## 🔑 REMEMBER THESE FOREVER

```
1.  IoT = Everyday devices connected to Internet
2.  OT = Industrial systems (SCADA, ICS)
3.  MQTT = Lightweight IoT messaging protocol
4.  MQTT default port = 1883
5.  Shodan = Google for Internet-connected devices
6.  Shodan search: port:1883 finds MQTT devices
7.  Shodan search: port:502 finds Modbus/SCADA
8.  CAN = Vehicle communication protocol
9.  CAN has NO authentication or encryption
10. vcan0 = virtual CAN interface for testing
11. candump -l = capture/log CAN traffic
12. canplayer -I = replay captured CAN messages
13. Replay attack = record and play back legitimate commands
14. MQTT messages visible in Wireshark (filter: mqtt)
15. IoT devices lack basic security = easy targets
```