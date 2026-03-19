# CRYPTOGRAPHY - ULTIMATE MIND MAP CHEATSHEET

---

## 🌳 THE BIG PICTURE

```
CRYPTOGRAPHY
│
├── WHAT? → Art of converting readable data into unreadable format
├── WHY?  → Protect data from unauthorized access
├── HOW?  → Using algorithms and keys to encrypt/decrypt
│
├── ORIGIN:
│   ├── Greek: kryptos (hidden) + graphia (writing)
│   └── = "The art of secret writing"
│
├── WHAT IT PROTECTS:
│   ├── Email messages
│   ├── Chat sessions
│   ├── Web transactions (banking, shopping)
│   ├── Personal data (passwords, PINs)
│   ├── Corporate data
│   ├── E-commerce applications
│   ├── Credit card numbers
│   └── Files and disks
│
├── KEY TERMS:
│   ├── Plain Text → Readable data (original)
│   ├── Cipher Text → Unreadable data (encrypted)
│   ├── Encryption → Plain text → Cipher text
│   ├── Decryption → Cipher text → Plain text
│   ├── Key → Secret used for encryption/decryption
│   ├── Hash → One-way function (can't reverse)
│   └── Certificate → Digital ID proving identity
│
└── TWO TYPES OF ENCRYPTION:
    │
    ├── SYMMETRIC ENCRYPTION
    │   ├── SAME key for encrypt AND decrypt
    │   ├── Also called: secret-key, shared-key, private-key
    │   ├── Fast but key sharing is a problem
    │   ├── Examples: AES, DES, 3DES, Blowfish
    │   │
    │   └── ANALOGY:
    │       ├── Like a padlock with ONE key
    │       ├── Both sender and receiver have SAME key
    │       └── Problem: How to share the key safely?
    │
    └── ASYMMETRIC ENCRYPTION
        ├── DIFFERENT keys for encrypt and decrypt
        ├── Public key (everyone knows) + Private key (only you)
        ├── Slower but solves key sharing problem
        ├── Examples: RSA, DSA, ECC
        │
        └── ANALOGY:
            ├── Like a mailbox
            ├── Anyone can PUT mail in (public key)
            └── Only owner can OPEN it (private key)
```

---

## 🖥️ LAB ENVIRONMENT MAP

```
NETWORK: 10.10.1.0/24
│
├── 🟩 Windows 11 (10.10.1.11)
│   ├── Login: Admin / Pa$$w0rd
│   ├── Role: Hashing and encryption machine
│   ├── Tools: CyberChef (web), CryptoForge, VeraCrypt
│   └── Used in: Lab 1, Lab 3
│
├── 🟦 Windows Server 2019 (10.10.1.19)
│   ├── Login: Administrator / Pa$$w0rd
│   ├── Role: Certificate creation and file sharing
│   ├── Tools: IIS Manager, CryptoForge Text
│   ├── Hosts: www.goodshopping.com
│   └── Used in: Lab 1 Task 2, Lab 2
│
└── 🟥 Parrot Security (10.10.1.13)
    ├── Login: attacker / toor
    ├── Role: AI-assisted cryptography
    ├── Tools: ShellGPT
    └── Used in: Lab 4
```

---

## 📘 LAB 1: ENCRYPT INFORMATION

### 🔴 TASK 1: MULTI-LAYER HASHING USING CyberChef

#### WHAT IS HASHING
```
HASHING:
│
├── WHAT? → Converting data into a fixed-length string (hash)
├── KEY PROPERTY → ONE-WAY (cannot reverse back to original)
├── PURPOSE → Verify data integrity, store passwords
│
├── NOT ENCRYPTION:
│   ├── Encryption = reversible (can decrypt)
│   └── Hashing = irreversible (cannot unhash)
│
├── COMMON HASH ALGORITHMS:
│   ├── MD5 → 128-bit hash (32 hex characters)
│   ├── SHA-1 → 160-bit hash (40 hex characters)
│   ├── SHA-256 → 256-bit hash (64 hex characters)
│   ├── SHA-512 → 512-bit hash (128 hex characters)
│   ├── CRC32 → 32-bit checksum
│   └── HMAC → Hash with a secret key
│
├── MULTI-LAYER HASHING:
│   ├── Apply hash function #1 to data → output1
│   ├── Apply hash function #2 to output1 → output2
│   ├── Apply hash function #3 to output2 → output3
│   └── Each layer adds more security
│
└── SIMPLE ANALOGY:
    ├── Like putting a fingerprint on a document
    ├── Fingerprint is UNIQUE to that document
    ├── Change one letter → completely different fingerprint
    └── Can't rebuild the document from the fingerprint
```

#### WHAT IS CyberChef
```
CyberChef:
│
├── WHAT? → Web-based tool for crypto operations
├── URL → https://gchq.github.io/CyberChef/
├── NICKNAME → "The Cyber Swiss Army Knife"
├── RUNS → In your browser (no install needed)
│
├── FEATURES:
│   ├── Hashing (MD5, SHA-1, SHA-256, etc.)
│   ├── Encoding (Base64, Hex, URL, etc.)
│   ├── Encryption/Decryption
│   ├── Data formatting
│   ├── Compression
│   └── Many more operations
│
└── INTERFACE:
    ├── Operations → Available functions (drag to Recipe)
    ├── Recipe → Steps to perform (like a cooking recipe)
    ├── Input → Your data to process
    ├── Output → Result after processing
    └── Auto Bake → Automatically generates output
```

#### HOW - Step by Step
```
Machine: Windows 11 (10.10.1.11)
│
├── STEP 1: Create test file
│   ├── Right-click Desktop → New → Text Document
│   ├── Name: Secret.txt
│   ├── Content: "My Account number is 0234569198"
│   └── Save and close
│
├── STEP 2: Open CyberChef
│   ├── Open browser
│   └── Go to: https://gchq.github.io/CyberChef/
│
├── STEP 3: Load input file
│   ├── Click "Open file as input" button
│   ├── Select: Secret.txt from Desktop
│   └── Content appears in Input section
│
├── STEP 4: Apply MD5 hash (Layer 1)
│   ├── Search "md5" in Operations
│   ├── Drag MD5 to Recipe section
│   ├── Ensure "Auto Bake" is checked
│   └── Output shows MD5 hash
│
├── STEP 5: Apply SHA1 hash (Layer 2)
│   ├── Search "sha1" in Operations
│   ├── Drag SHA1 to Recipe section
│   ├── Set rounds: 80
│   └── Output shows SHA1 of the MD5 value
│
├── STEP 6: Apply HMAC hash (Layer 3)
│   ├── Search "hmac" in Operations
│   ├── Drag HMAC to Recipe section
│   ├── Key: 12
│   ├── Hashing function: MD5
│   └── Output shows HMAC of the SHA1 hash
│
└── RESULT: Triple-layered hash!
    ├── Original → MD5 → SHA1 → HMAC
    └── Each layer makes it harder to crack

ADDITIONAL FEATURES:
├── Set breakpoint → Pauses execution before running
├── Disable Operation → Skips that step
└── Auto Bake → Automatically updates output
```

#### MULTI-LAYER HASHING FLOW
```
INPUT: "My Account number is 0234569198"
        │
        ▼
   ┌─────────┐
   │  MD5     │  Layer 1
   │  Hash    │  128-bit output
   └────┬────┘
        │
        ▼
   ┌─────────┐
   │  SHA1    │  Layer 2
   │  Hash    │  160-bit output
   └────┬────┘
        │
        ▼
   ┌─────────┐
   │  HMAC    │  Layer 3
   │  (MD5)   │  With key "12"
   └────┬────┘
        │
        ▼
   FINAL HASH OUTPUT
   (Nearly impossible to reverse!)
```

---

### 🔴 TASK 2: FILE AND TEXT ENCRYPTION USING CryptoForge

#### WHAT IS CryptoForge
```
CryptoForge:
│
├── WHAT? → File and text encryption software
├── PURPOSE → Protect sensitive files and messages
├── HOW? → Uses strong encryption algorithms with passwords
│
├── TWO MODES:
│   ├── File Encryption → Encrypt entire files
│   └── Text Encryption → Encrypt text messages
│
├── KEY FEATURES:
│   ├── Strong encryption algorithms
│   ├── Password-based protection
│   ├── Original file deleted after encryption
│   ├── Encrypted files can be shared
│   └── Decrypt with correct password only
│
└── FILE EXTENSION:
    └── Encrypted files get .cfd extension
```

#### HOW - Step by Step
```
PART A: ENCRYPT A FILE
│
├── Machine: Windows 11 (10.10.1.11)
│
├── STEP 1: Navigate to file
│   └── E:\CEH-Tools\CEHv13 Module 20 Cryptography\
│       Cryptography Tools\CryptoForge\
│
├── STEP 2: Encrypt the file
│   ├── Right-click Confidential.txt
│   ├── Click "Show more options"
│   ├── Select "Encrypt"
│   ├── Enter passphrase: qwerty@1234
│   ├── Confirm passphrase: qwerty@1234
│   └── Click OK
│
├── STEP 3: Result
│   ├── Original .txt file is DELETED
│   ├── New encrypted .cfd file created
│   └── Cannot open without password
│
└── STEP 4: Decrypt (on Windows Server 2019)
    ├── Navigate to: Z:\CEHv13 Module 20\...\CryptoForge\
    ├── Double-click encrypted .cfd file
    ├── Enter passphrase: qwerty@1234
    ├── Click OK
    └── File decrypted! Can view contents


PART B: ENCRYPT A TEXT MESSAGE
│
├── Machine: Windows Server 2019 (10.10.1.19)
│
├── STEP 1: Open CryptoForge Text
│   ├── Search "crypto" in search bar
│   └── Launch CryptoForge Text
│
├── STEP 2: Type and encrypt message
│   ├── Type your message in the window
│   ├── Click "Encrypt" from toolbar
│   ├── Enter passphrase: test@123
│   ├── Confirm passphrase: test@123
│   └── Click OK → Message becomes encrypted gibberish
│
├── STEP 3: Save encrypted message
│   ├── File → Save
│   ├── Navigate to shared location
│   ├── Filename: Secret Message.cfd
│   └── Click Save
│
└── STEP 4: Decrypt (on Windows 11)
    ├── Navigate to encrypted file location
    ├── Double-click: Secret Message.cfd
    ├── CryptoForge Text opens (encrypted text shown)
    ├── Click "Decrypt" from toolbar
    ├── Enter passphrase: test@123
    ├── Click OK
    └── Message appears in PLAIN TEXT!
```

---

## 📘 LAB 2: CREATE SELF-SIGNED CERTIFICATE

### WHAT IS A SELF-SIGNED CERTIFICATE
```
SELF-SIGNED CERTIFICATE:
│
├── WHAT? → Digital certificate signed by its own creator
├── PURPOSE → Enable HTTPS/SSL on websites
├── USED FOR → Testing, internal servers
│
├── NORMAL CERTIFICATE:
│   ├── Issued by Certificate Authority (CA)
│   ├── Trusted by browsers automatically
│   └── Costs money
│
├── SELF-SIGNED CERTIFICATE:
│   ├── Created by yourself
│   ├── NOT trusted by browsers (shows warning)
│   ├── Free to create
│   └── Good for testing/development
│
└── WHAT IT ENABLES:
    ├── HTTPS instead of HTTP
    ├── Encrypted connection (SSL/TLS)
    ├── Port 443 instead of port 80
    └── Padlock icon in browser (with warning)
```

### 🔴 TASK 1: CREATE AND USE SELF-SIGNED CERTIFICATES

#### HOW - Step by Step
```
Machine: Windows Server 2019 (10.10.1.19)
Target site: www.goodshopping.com
│
├── STEP 1: Verify HTTPS doesn't work yet
│   ├── Open Firefox
│   ├── Go to: https://www.goodshopping.com
│   └── Result: "Unable to connect" error
│       (No SSL certificate = HTTPS doesn't work)
│
├── STEP 2: Open IIS Manager
│   ├── Search "iis" in search bar
│   └── Select "Internet Information Services (IIS) Manager"
│
├── STEP 3: Create self-signed certificate
│   ├── Click machine name in left pane
│   ├── Double-click "Server Certificates" in IIS section
│   ├── Click "Create Self-Signed Certificate" (right pane)
│   ├── Friendly name: GoodShopping
│   ├── Store: Personal
│   └── Click OK
│
├── STEP 4: Bind certificate to website
│   ├── Expand Sites → select GoodShopping
│   ├── Click "Bindings..." (right pane)
│   ├── Click "Add..."
│   ├── Type: https
│   ├── Port: 443 (auto-filled)
│   ├── IP address: 10.10.1.19
│   ├── Host name: www.goodshopping.com
│   ├── SSL certificate: GoodShopping
│   └── Click OK → Close
│
├── STEP 5: Refresh the site
│   ├── Right-click GoodShopping site
│   └── Click Refresh
│
└── STEP 6: Verify HTTPS works
    ├── Open Firefox
    ├── Go to: https://www.goodshopping.com
    ├── Warning appears → Click "Advanced"
    ├── Click "Accept the Risk and Continue"
    └── Website loads over HTTPS! ✅
```

#### CERTIFICATE CREATION FLOW
```
BEFORE:                         AFTER:
│                                │
├── http://goodshopping.com      ├── https://goodshopping.com ✅
│   Port 80                      │   Port 443
│   No encryption                │   SSL/TLS encryption
│   Anyone can read traffic      │   Traffic is encrypted
│                                │
├── https://goodshopping.com     ├── Self-signed certificate
│   ERROR! Can't connect         │   Browser warns but works
│                                │
└── INSECURE                     └── SECURE (with warning)
```

---

## 📘 LAB 3: DISK ENCRYPTION

### 🔴 TASK 1: DISK ENCRYPTION USING VeraCrypt

#### WHAT IS VeraCrypt
```
VeraCrypt:
│
├── WHAT? → Disk encryption software
├── PURPOSE → Create encrypted virtual disks (volumes)
├── HOW? → On-the-fly encryption (automatic)
│
├── ON-THE-FLY MEANS:
│   ├── Data encrypted automatically BEFORE saving
│   ├── Data decrypted automatically AFTER loading
│   ├── No user intervention needed
│   └── Transparent to the user
│
├── WHAT IT ENCRYPTS:
│   ├── File names
│   ├── Folder names
│   ├── Free space
│   ├── Metadata
│   └── EVERYTHING in the volume
│
├── DEFAULT ALGORITHM: AES (128-bit block)
│
└── WHY USE IT:
    ├── Even if attacker gets the file
    ├── They can't read it without password
    ├── Volume appears as random data
    └── Entire filesystem is encrypted
```

#### HOW - Step by Step
```
Machine: Windows 11 (10.10.1.11)
│
├── PHASE 1: CREATE ENCRYPTED VOLUME
│   │
│   ├── STEP 1: Launch VeraCrypt
│   │   ├── Search "vera" in search bar
│   │   └── Open VeraCrypt
│   │
│   ├── STEP 2: Start Volume Creation
│   │   ├── Click "Create Volume"
│   │   ├── Select "Create an encrypted file container"
│   │   └── Click Next
│   │
│   ├── STEP 3: Volume Type
│   │   └── Keep default → Click Next
│   │
│   ├── STEP 4: Volume Location
│   │   ├── Click "Select File..."
│   │   ├── Navigate to Desktop
│   │   ├── File name: MyVolume
│   │   ├── Click Save
│   │   └── Click Next
│   │
│   ├── STEP 5: Encryption Options
│   │   ├── Algorithm: AES (default)
│   │   └── Click Next
│   │
│   ├── STEP 6: Volume Size
│   │   ├── Select MB
│   │   ├── Size: 5
│   │   └── Click Next
│   │
│   ├── STEP 7: Set Password
│   │   ├── Password: qwerty@123
│   │   ├── Confirm: qwerty@123
│   │   ├── Click Next
│   │   └── Click Yes on warning
│   │
│   ├── STEP 8: Format Volume
│   │   ├── Filesystem: FAT
│   │   ├── Cluster: Default
│   │   ├── Check the checkbox under Random Pool section
│   │   ├── Move mouse randomly for 30+ seconds
│   │   ├── Click Format
│   │   ├── Wait for creation
│   │   └── Click OK → Exit
│   │
│   └── MyVolume file created on Desktop
│
│
├── PHASE 2: MOUNT THE ENCRYPTED VOLUME
│   │
│   ├── STEP 1: Select drive letter
│   │   └── In VeraCrypt, select: I:
│   │
│   ├── STEP 2: Select volume file
│   │   ├── Click "Select File..."
│   │   ├── Navigate to Desktop
│   │   ├── Select: MyVolume
│   │   └── Click Open
│   │
│   ├── STEP 3: Mount
│   │   ├── Click "Mount"
│   │   ├── Enter password: qwerty@123
│   │   └── Click OK
│   │
│   └── RESULT: I: drive appears in This PC!
│       └── It's a virtual encrypted disk
│
│
├── PHASE 3: USE THE ENCRYPTED VOLUME
│   │
│   ├── STEP 1: Create a test file
│   │   ├── Create Test.txt on Desktop
│   │   ├── Type some text
│   │   └── Save
│   │
│   ├── STEP 2: Copy to encrypted volume
│   │   ├── Copy Test.txt
│   │   └── Paste into I: drive
│   │
│   └── File is now ENCRYPTED inside the volume!
│
│
└── PHASE 4: DISMOUNT
    ├── In VeraCrypt, click "Dismount"
    ├── Click "Exit"
    ├── I: drive DISAPPEARS from This PC
    └── Data is completely hidden and encrypted!
```

#### VERACRYPT FLOW VISUAL
```
CREATE:
Desktop/MyVolume (5MB encrypted container)
    │
    ▼
MOUNT (password: qwerty@123):
MyVolume → I: drive (virtual disk)
    │
    ▼
USE:
Copy files to I: drive → automatically encrypted
    │
    ▼
DISMOUNT:
I: drive disappears → files hidden in MyVolume
    │
    ▼
WITHOUT PASSWORD:
MyVolume = unreadable random data
Nobody can see your files!
```

---

## 📘 LAB 4: CRYPTOGRAPHY USING AI

### 🔴 TASK 1: USING ShellGPT

#### ALL ShellGPT CRYPTO COMMANDS
```bash
# Setup
bash sgpt.sh
# Enter activation key

# === HASHING ===

# Calculate MD5 hash
sgpt --shell "Calculate MD5 hash of text 'My Account number is 0234569198'"

# Multi-layer hashing (MD5 → SHA1)
sgpt --shell "Calculate MD5 hash of text 'My Account number is 0234569198' and calculate the SHA1 hash value of the MD5 value"

# Hash a file (CRC32)
sgpt --chat hash --shell "Calculate CRC32 hash of the file passwords.txt located at /home/attacker"

# === ENCODING ===

# Encode text to Base64
sgpt --shell "Encode 'Hello World' text using base64 algorithm and save the result to Output.txt file"

# Decode Base64
sgpt --shell "Decode the contents of encoded Output.txt file located at /home/attacker using base64 algorithm"

# View encoded file
pluma Output.txt

# View decoded file
pluma "Decoded Output.txt"
```

#### HOW - Step by Step
```
Machine: Parrot Security (10.10.1.13)
│
├── STEP 1: Setup ShellGPT
│   ├── sudo su (password: toor)
│   ├── bash sgpt.sh
│   └── Enter activation key
│
├── STEP 2: Calculate MD5 hash
│   ├── sgpt --shell "Calculate MD5 hash of text
│   │   'My Account number is 0234569198'"
│   └── Type E → Enter
│
├── STEP 3: Multi-layer hash
│   ├── sgpt --shell "Calculate MD5 hash of text
│   │   'My Account number is 0234569198'
│   │   and calculate the SHA1 hash value
│   │   of the MD5 value"
│   └── Type E → Enter
│
├── STEP 4: Hash a file
│   ├── sgpt --chat hash --shell "Calculate CRC32
│   │   hash of the file passwords.txt
│   │   located at /home/attacker"
│   └── Type E → Enter
│
├── STEP 5: Encode to Base64
│   ├── sgpt --shell "Encode 'Hello World' text
│   │   using base64 algorithm and save
│   │   the result to Output.txt file"
│   ├── Type E → Enter
│   ├── pluma Output.txt → see encoded data
│   └── Encoded value: SGVsbG8gV29ybGQ=
│
└── STEP 6: Decode from Base64
    ├── sgpt --shell "Decode the contents of encoded
    │   Output.txt file located at /home/attacker
    │   using base64 algorithm"
    ├── Type E → Enter
    └── Result: "Hello World"
```

---

## 📊 HASH ALGORITHMS COMPARISON

```
ALGORITHM  │ OUTPUT SIZE  │ HEX CHARS │ SECURITY   │ SPEED
───────────┼──────────────┼───────────┼────────────┼──────
MD5        │ 128-bit      │ 32        │ WEAK       │ Fast
SHA-1      │ 160-bit      │ 40        │ WEAK       │ Fast
SHA-256    │ 256-bit      │ 64        │ STRONG     │ Medium
SHA-512    │ 512-bit      │ 128       │ STRONG     │ Slower
CRC32      │ 32-bit       │ 8         │ Not crypto │ Fastest
HMAC       │ Varies       │ Varies    │ STRONG     │ Medium
           │ (uses key)   │           │            │
```

---

## ❓ ANSWERS TO ALL QUESTIONS

```
Q 20.1.1.1 → Which button pauses execution before running in CyberChef?
ANSWER: Set breakpoint

Q 20.1.2.1 → Extension of encrypted CryptoForge file?
ANSWER: .cfd

Q 20.2.1.1 → Port number on which HTTPS runs?
ANSWER: 443

Q 20.3.1.1 → Encryption algorithm with 128-bit block used in VeraCrypt?
ANSWER: AES

Q 20.4.1.1 → Base64 encoded form of 'Hello World'?
ANSWER: SGVsbG8gV29ybGQ=
```

---

## 🧩 HOW ALL LABS CONNECT

```
COMPLETE CRYPTOGRAPHY UNDERSTANDING:
│
├── LAB 1: ENCRYPT INFORMATION
│   ├── Task 1: CyberChef → Multi-layer hashing (MD5→SHA1→HMAC)
│   ├── Task 2: CryptoForge → Encrypt files and text messages
│   └── LESSON: Multiple methods to protect data
│
├── LAB 2: CERTIFICATES
│   ├── Task 1: IIS → Create self-signed SSL certificate
│   ├── Enable HTTPS on websites
│   └── LESSON: HTTPS requires certificates for encryption
│
├── LAB 3: DISK ENCRYPTION
│   ├── Task 1: VeraCrypt → Create encrypted virtual disk
│   ├── Hide and protect files in encrypted volumes
│   └── LESSON: Even if system is hacked, encrypted data is safe
│
└── LAB 4: AI-ASSISTED CRYPTOGRAPHY
    ├── Task 1: ShellGPT → Automate hashing and encoding
    └── LESSON: AI can perform crypto operations quickly

DATA PROTECTION LAYERS:
Hashing → File Encryption → SSL Certificates → Disk Encryption
```

---

## 🛡️ DEFENSE CHEATSHEET

```
CRYPTOGRAPHY BEST PRACTICES:
│
├── HASHING:
│   ├── Use SHA-256 or SHA-512 (NOT MD5 or SHA-1)
│   ├── Add salt to password hashes
│   ├── Use bcrypt/scrypt for password storage
│   └── Multi-layer hashing for extra security
│
├── ENCRYPTION:
│   ├── Use AES-256 for symmetric encryption
│   ├── Use RSA-2048+ for asymmetric encryption
│   ├── Use strong, unique passwords/keys
│   ├── Never store encryption keys with encrypted data
│   └── Rotate keys regularly
│
├── CERTIFICATES:
│   ├── Use CA-signed certificates in production
│   ├── Self-signed only for testing/development
│   ├── Keep private keys secure
│   ├── Renew certificates before expiry
│   └── Always use HTTPS for sensitive sites
│
├── DISK ENCRYPTION:
│   ├── Encrypt laptops and portable devices
│   ├── Use strong passwords for volumes
│   ├── Dismount when not in use
│   └── Backup encryption keys securely
│
└── GENERAL:
    ├── Encrypt data at rest AND in transit
    ├── Use up-to-date algorithms
    ├── Avoid deprecated algorithms (DES, MD5, SHA-1)
    ├── Implement proper key management
    └── Regular security audits
```

---

## 🔑 REMEMBER THESE FOREVER

```
1.  Encryption = REVERSIBLE (can decrypt with key)
2.  Hashing = IRREVERSIBLE (one-way function)
3.  Symmetric = SAME key for encrypt and decrypt
4.  Asymmetric = DIFFERENT keys (public + private)
5.  AES = Standard encryption algorithm (128-bit block)
6.  MD5 = 128-bit hash (WEAK, don't use for security)
7.  SHA-256 = 256-bit hash (STRONG, recommended)
8.  HTTPS runs on port 443
9.  .cfd = CryptoForge encrypted file extension
10. VeraCrypt = on-the-fly disk encryption
11. CyberChef = web-based "Swiss Army Knife" for crypto
12. Base64("Hello World") = SGVsbG8gV29ybGQ=
13. Set breakpoint = pauses execution in CyberChef
14. Self-signed certificate ≠ trusted by browsers
15. Always encrypt sensitive data before sharing!
```