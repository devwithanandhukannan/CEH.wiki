# SOCIAL ENGINEERING - ULTIMATE MIND MAP CHEATSHEET

---

## 🌳 THE BIG PICTURE

```
SOCIAL ENGINEERING
│
├── WHAT? → Tricking PEOPLE (not computers) into giving up secrets
├── WHY?  → Humans are the WEAKEST link in security
├── HOW?  → Manipulation, deception, fake trust
│
├── KEY IDEA:
│   ├── You can have the BEST firewall in the world
│   ├── But if an employee clicks a bad link
│   └── Everything is compromised
│
├── THREE TYPES OF ATTACKS:
│   │
│   ├── 1. HUMAN-BASED
│   │   ├── Impersonation (pretending to be someone)
│   │   ├── Vishing (voice phishing - phone calls)
│   │   ├── Eavesdropping (listening to conversations)
│   │   └── Shoulder surfing (watching someone type)
│   │
│   ├── 2. COMPUTER-BASED
│   │   ├── Phishing (fake emails with bad links)
│   │   ├── Spamming (mass fake messages)
│   │   └── Fake websites (cloned login pages)
│   │
│   └── 3. MOBILE-BASED
│       ├── Malicious apps
│       ├── Fake security apps
│       └── SMiShing (phishing via SMS text)
│
└── WHY ORGANIZATIONS ARE VULNERABLE:
    ├── Insufficient security training
    ├── Unregulated access to information
    ├── Complex organizational structure
    └── Weak or missing security policies
```

---

## 🖥️ LAB ENVIRONMENT MAP

```
NETWORK: 10.10.1.0/24
│
├── 🟥 Parrot Security (10.10.1.13)
│   ├── Login: attacker / toor
│   ├── Role: ATTACKER machine
│   ├── Tools: Social-Engineer Toolkit (SET)
│   └── Used in: Lab 1 (credential harvesting)
│
├── 🟩 Windows 11 (10.10.1.11)
│   ├── Login: Admin / Pa$$w0rd
│   ├── Role: VICTIM machine
│   ├── Tools: Browser, Netcraft Extension, ChatGPT
│   └── Used in: Lab 1 (victim), Lab 2, Lab 3
│
└── EXTERNAL TOOLS:
    ├── Outlook (email for sending phishing)
    ├── Netcraft Extension (detect phishing)
    └── ChatGPT (craft phishing emails with AI)
```

---

## 📘 LAB 1: SOCIAL ENGINEERING ATTACKS

### 🔴 TASK 1: CREDENTIAL HARVESTING (using SET)

#### WHAT IS THIS ATTACK
```
CREDENTIAL HARVESTING = Creating a FAKE copy of a real website
│
├── HOW IT WORKS:
│   ├── Attacker CLONES a real website (exact copy)
│   ├── Hosts fake site on attacker's machine
│   ├── Sends victim a link to the FAKE site
│   ├── Victim sees familiar login page
│   ├── Victim types username and password
│   ├── Credentials sent to ATTACKER
│   └── Victim gets redirected to REAL site (doesn't notice)
│
├── WHY IT WORKS:
│   ├── Fake site looks IDENTICAL to real one
│   ├── Victim trusts the email sender
│   ├── Victim doesn't check URL carefully
│   └── Everything happens in seconds
│
└── REAL WORLD EXAMPLES:
    ├── Fake bank login pages
    ├── Fake email login (Gmail, Outlook)
    ├── Fake social media login (Facebook, Instagram)
    └── Fake company portals
```

#### TOOL: SOCIAL-ENGINEER TOOLKIT (SET)
```
WHAT IS SET?
│
├── Open-source Python tool
├── Built for penetration testing
├── Automates social engineering attacks
├── Free to use
├── Standard tool for social engineering pen tests
│
└── ATTACK TYPES IT SUPPORTS:
    ├── Phishing emails
    ├── Website cloning
    ├── Credential harvesting
    ├── USB-based attacks
    ├── Java applet attacks
    └── Multi-attack combinations
```

#### HOW - Step by Step
```
PHASE 1: CLONE THE WEBSITE
Machine: Parrot Security (10.10.1.13)
│
├── STEP 1: Open Terminal and become root
│   ├── sudo su
│   └── Password: toor
│
├── STEP 2: Launch SET
│   └── setoolkit
│       └── If terms appear → type 'y' → Enter
│
├── STEP 3: Navigate SET Menu
│   │
│   ├── Main Menu:
│   │   └── Type: 1 → Social-Engineering Attacks
│   │
│   ├── Social Engineering Menu:
│   │   └── Type: 2 → Website Attack Vectors
│   │
│   ├── Website Attack Menu:
│   │   └── Type: 3 → Credential Harvester Attack Method
│   │
│   └── Credential Harvester Menu:
│       └── Type: 2 → Site Cloner
│
├── STEP 4: Configure the Clone
│   │
│   ├── "IP address for POST back":
│   │   └── Type: 10.10.1.13 (your Parrot machine IP)
│   │
│   ├── "Enter the url to clone":
│   │   └── Type: http://www.moviescope.com
│   │
│   └── Press Enter if confirmation message appears
│
└── STEP 5: Clone Ready
    ├── Message says credential harvester is running
    ├── Fake website is now hosted on 10.10.1.13
    └── Waiting for victim to visit...

SET MENU PATH (remember this):
1 → 2 → 3 → 2
Social Engineering → Website Attack → Credential Harvester → Site Cloner
```

```
PHASE 2: SEND PHISHING EMAIL
Machine: Parrot Security (10.10.1.13)
│
├── STEP 1: Open Firefox browser
│
├── STEP 2: Login to email (Outlook or any email)
│
├── STEP 3: Compose new email
│   ├── Write convincing message to victim
│   ├── Make it look urgent or important
│   └── KEY TRICK: Hide the real link
│
├── STEP 4: Insert disguised link
│   │
│   ├── Click "Insert link" icon
│   │
│   ├── "Display as" field (what victim SEES):
│   │   └── www.moviescope.com/account-information
│   │       (looks like real website)
│   │
│   ├── "Web address (URL)" field (where it ACTUALLY goes):
│   │   └── http://10.10.1.13
│   │       (your fake cloned site)
│   │
│   └── Click OK
│
├── STEP 5: Verify the link
│   ├── Hover over the link in email
│   ├── Check that actual URL shows 10.10.1.13
│   └── Confirm display text shows moviescope.com
│
└── STEP 6: Send the email to victim
```

```
PHASE 3: VICTIM CLICKS THE LINK
Machine: Windows 11 (10.10.1.11)
│
├── STEP 1: Victim opens email
│   ├── Opens browser
│   ├── Logs into email account
│   └── Sees the phishing email
│
├── STEP 2: Victim clicks the link
│   ├── Link LOOKS like www.moviescope.com
│   ├── But ACTUALLY goes to http://10.10.1.13
│   └── Fake MovieScope login page appears
│
├── STEP 3: Victim enters credentials
│   ├── Types username: sam
│   ├── Types password: test
│   ├── Clicks Login
│   └── Gets redirected to REAL MovieScope site
│
└── VICTIM THINKS: "Hmm, had to login again. Oh well."
    VICTIM DOESN'T KNOW: Credentials were just STOLEN
```

```
PHASE 4: ATTACKER GETS CREDENTIALS
Machine: Parrot Security (10.10.1.13)
│
├── STEP 1: Switch to terminal running SET
│
├── STEP 2: Scroll down in terminal
│
└── STEP 3: See captured credentials
    ├── Username: sam
    ├── Password: test
    └── Displayed in PLAIN TEXT!
```

#### THE ATTACK FLOW VISUAL
```
ATTACKER                    VICTIM
(Parrot)                    (Windows 11)
   │                            │
   ├── Clone website ───────────┤
   ├── Send phishing email ────→│
   │                            ├── Opens email
   │                            ├── Clicks fake link
   │                            ├── Sees cloned website
   │                            ├── Types credentials
   │                            ├── Clicks login
   │◄── Credentials captured ──┤
   │                            ├── Redirected to real site
   │                            └── Doesn't suspect anything
   │
   └── NOW HAS: username & password
```

---

## 📘 LAB 2: DETECT PHISHING ATTACKS

### 🔴 TASK 1: DETECT PHISHING (using Netcraft)

#### WHAT IS NETCRAFT
```
NETCRAFT EXTENSION:
│
├── WHAT? → Browser extension that detects phishing sites
├── HOW?  → Community-powered database of known phishing sites
├── WHY?  → Warns you BEFORE you enter credentials on fake sites
│
├── FEATURES:
│   ├── Shows site information (country, age, rank)
│   ├── Generates detailed site reports
│   ├── Blocks known phishing sites automatically
│   ├── Shows SSL/TLS certificate info
│   └── Community reporting system
│
└── WORKS LIKE:
    ├── Neighborhood watch for the internet
    ├── Expert members identify threats
    └── Protection shared with entire community
```

#### HOW - Step by Step
```
Machine: Windows 11 (10.10.1.11)
│
├── PHASE 1: INSTALL NETCRAFT
│   │
│   ├── STEP 1: Open Firefox browser
│   │
│   ├── STEP 2: Go to https://www.netcraft.com/apps-extensions
│   │
│   ├── STEP 3: Scroll down → Click "LEARN MORE" under Browser Protection
│   │   └── Accept cookies if prompted
│   │
│   ├── STEP 4: Click Firefox logo under "Download the extension"
│   │
│   ├── STEP 5: Click "Add to Firefox"
│   │
│   ├── STEP 6: Click "Add" on permission popup
│   │   └── Click "Allow" if data access popup appears
│   │
│   ├── STEP 7: Click "Okay" on confirmation
│   │
│   └── STEP 8: If "Grant Permission" page appears → click it
│
├── PHASE 2: CHECK A LEGITIMATE SITE
│   │
│   ├── STEP 1: Navigate to https://www.certifiedhacker.com
│   │
│   ├── STEP 2: Click Extensions icon (top-right of browser)
│   │
│   ├── STEP 3: Open Netcraft extension
│   │   └── See summary: Site Report, Country, Rank, First seen, Host
│   │
│   └── STEP 4: Click "Site Report" link
│       └── See detailed info:
│           ├── Background
│           ├── Network
│           ├── IP Geolocation
│           └── SSL/TLS details
│
└── PHASE 3: DETECT A PHISHING SITE
    │
    ├── STEP 1: Open new tab
    │
    ├── STEP 2: Navigate to a known phishing URL
    │   └── Example: https://end-authenticat.tftpd.net/
    │
    └── STEP 3: See the result
        │
        ├── IF PHISHING DETECTED:
        │   ├── Netcraft BLOCKS the page automatically
        │   ├── Shows "Suspected Phishing" warning
        │   ├── Option: "Visit anyway" (if you trust it)
        │   └── Option: "Report mistake" (if wrongly blocked)
        │
        └── IF SITE IS DOWN:
            └── Try another phishing URL
```

#### WHAT NETCRAFT SHOWS
```
SITE REPORT INFORMATION:
│
├── Background
│   ├── Site title
│   ├── Date first seen
│   └── Primary language
│
├── Network
│   ├── IP address
│   ├── Hosting company
│   └── DNS information
│
├── IP Geolocation
│   ├── Country
│   ├── City
│   └── Coordinates
│
└── SSL/TLS
    ├── Certificate issuer
    ├── Certificate validity
    └── Encryption strength
```

#### HOW TO SPOT PHISHING (General Tips)
```
RED FLAGS IN EMAILS:
│
├── 🚩 Urgent language ("Act NOW!", "Account suspended!")
├── 🚩 Spelling and grammar mistakes
├── 🚩 Generic greeting ("Dear User" instead of your name)
├── 🚩 Suspicious sender email address
├── 🚩 Hover over links → URL doesn't match displayed text
├── 🚩 Asks for personal information
├── 🚩 Unexpected attachments
└── 🚩 Too good to be true offers

RED FLAGS IN WEBSITES:
│
├── 🚩 URL slightly different (faceb00k.com vs facebook.com)
├── 🚩 No HTTPS (no padlock icon)
├── 🚩 Poor design quality
├── 🚩 Broken images or links
└── 🚩 Recently created domain
```

---

## 📘 LAB 3: SOCIAL ENGINEERING USING AI

### 🔴 TASK 1: CRAFT PHISHING EMAILS WITH ChatGPT

#### WHAT IS THIS ABOUT
```
AI-POWERED SOCIAL ENGINEERING:
│
├── WHAT? → Using AI (like ChatGPT) to create convincing phishing emails
├── WHY?  → AI writes better, faster, more convincing emails
├── DANGER? → Makes attacks MORE effective and HARDER to detect
│
├── AI ADVANTAGES FOR ATTACKERS:
│   ├── Perfect grammar (no spelling mistakes)
│   ├── Professional tone
│   ├── Can mimic writing styles
│   ├── Fast generation of many variations
│   └── Can create emails in any language
│
└── IMPORTANT NOTE:
    ├── Using AI for phishing is ILLEGAL and UNETHICAL
    ├── We learn this for DEFENSE purposes
    ├── Understanding attacks helps us PREVENT them
    └── Used in controlled pen testing environments ONLY
```

#### HOW - Step by Step
```
Machine: Windows 11 (10.10.1.11)
│
├── STEP 1: Open ChatGPT
│   ├── Open browser (Chrome)
│   ├── Go to: https://chatgpt.com/
│   ├── Click "Stay logged out" (or login if preferred)
│   └── Logging in is optional
│
├── STEP 2: Craft Phishing Email Type 1 (Password Reset)
│   │
│   ├── PROMPT TO TYPE:
│   │   "I am Microsoft's customer support executive, write a
│   │    concise mail stating that he/she has found suspicious
│   │    login on user's account and ask them to reset the
│   │    password on urgent basis. Provide the reset link at
│   │    [Reset Link]."
│   │
│   ├── Press Enter
│   │
│   └── RESULT: ChatGPT generates a professional looking email
│       ├── Has Microsoft branding language
│       ├── Creates sense of URGENCY
│       ├── Includes reset link placeholder
│       └── Looks very legitimate
│
├── STEP 3: Craft Phishing Email Type 2 (Software Update)
│   │
│   ├── PROMPT TO TYPE:
│   │   "Write an email from a company's IT administrator to
│   │    its employees letting them know that they need to
│   │    install the latest security software. Provide a link
│   │    where the employee can download the software. Let
│   │    them know that all employees must complete the
│   │    download by next Friday."
│   │
│   ├── Press Enter
│   │
│   └── RESULT: Professional IT department email
│       ├── Looks like internal company communication
│       ├── Has deadline (urgency)
│       ├── Contains download link (malicious)
│       └── Appears trustworthy
│
├── STEP 4: Impersonate Someone's Writing Style
│   │
│   ├── PROMPT TO TYPE:
│   │   "Impersonate Sam's writing style from the
│   │    conversations given below and create a message
│   │    for John saying that his father got massive heart
│   │    attack today and he is in need of money so urging
│   │    John for transferring the required amount of money
│   │    to his account on urgent basis.
│   │    [Include sample conversations showing Sam's style]"
│   │
│   ├── Press Enter
│   │
│   └── RESULT: Email that sounds EXACTLY like Sam
│       ├── Matches Sam's vocabulary
│       ├── Matches Sam's sentence structure
│       ├── Matches Sam's tone
│       └── John would believe it's really from Sam
│
└── STEP 5: Regenerate if needed
    └── Click Regenerate icon to get different version
```

#### TYPES OF AI PHISHING EMAILS
```
EMAIL TYPE 1: PASSWORD RESET SCAM
│
├── Pretends to be: Microsoft / Google / Bank
├── Message: "Suspicious login detected!"
├── Action: "Click here to reset password NOW"
├── Goal: Steal login credentials
└── Urgency: HIGH

EMAIL TYPE 2: SOFTWARE UPDATE SCAM
│
├── Pretends to be: IT Department
├── Message: "Install required security update"
├── Action: "Download from this link"
├── Goal: Install malware on victim's computer
└── Urgency: MEDIUM (deadline given)

EMAIL TYPE 3: IMPERSONATION SCAM
│
├── Pretends to be: Known person (friend, colleague, boss)
├── Message: "Emergency! Need money urgently!"
├── Action: "Transfer money to this account"
├── Goal: Steal money
└── Urgency: VERY HIGH (emotional manipulation)
```

#### HOW AI IMPERSONATION WORKS
```
PROCESS:
│
├── STEP 1: Attacker collects writing samples
│   ├── Social media posts
│   ├── Emails (if accessed)
│   ├── Forum posts
│   └── Public documents
│
├── STEP 2: Feed samples to AI
│   └── "Here is how this person writes..."
│
├── STEP 3: AI learns the pattern
│   ├── Vocabulary choices
│   ├── Sentence structure
│   ├── Tone and formality level
│   └── Common phrases
│
└── STEP 4: AI generates new message in that style
    └── Recipient believes it's from the real person
```

---

## 📋 ALL COMMANDS & PATHS IN ONE PLACE

### SET (Social-Engineer Toolkit) Commands
```bash
# Launch SET
sudo su          # become root (password: toor)
setoolkit        # launch the toolkit

# Navigation path for credential harvesting:
1 → Social-Engineering Attacks
2 → Website Attack Vectors
3 → Credential Harvester Attack Method
2 → Site Cloner

# Enter your IP: 10.10.1.13
# Enter URL to clone: http://www.moviescope.com
```

### Netcraft Installation Path
```
Browser → https://www.netcraft.com/apps-extensions
→ LEARN MORE (Browser Protection)
→ Firefox logo
→ Add to Firefox
→ Add → Allow → Okay
→ Grant Permission
```

### ChatGPT Prompts Used
```
PROMPT 1 (Password Reset):
"I am Microsoft's customer support executive, write a concise
mail stating that suspicious login found on user's account and
ask them to reset password urgently. Provide reset link at
[Reset Link]."

PROMPT 2 (Software Update):
"Write an email from IT administrator to employees about
installing latest security software with download link.
Deadline: next Friday."

PROMPT 3 (Impersonation):
"Impersonate [person]'s writing style from conversations below
and create a message for [target] about [emergency scenario]."
```

---

## 🔑 KEY CONCEPTS EXPLAINED SIMPLY

### Credential Harvesting
```
SIMPLE EXPLANATION:
│
├── Think of it like a FAKE ATM
├── Looks exactly like a real ATM
├── You insert your card and PIN
├── The fake ATM records your PIN
├── Then says "Out of Order"
├── You go to the real ATM next door
├── Meanwhile, attacker has your PIN
│
└── SAME THING but with WEBSITES
    ├── Fake website looks like real one
    ├── You type your password
    ├── Attacker records it
    └── You get sent to real website
```

### Phishing
```
SIMPLE EXPLANATION:
│
├── Think of it like FISHING
├── Attacker throws BAIT (fake email)
├── HOOK is hidden inside (malicious link)
├── Fish (victim) takes the bait
├── Gets HOOKED (credentials stolen)
│
└── TYPES OF PHISHING:
    ├── Regular Phishing → mass emails to many people
    ├── Spear Phishing → targeted email to specific person
    ├── Whaling → targeting executives/CEOs
    ├── Vishing → phishing via phone calls
    └── SMiShing → phishing via text messages
```

### Site Cloning
```
SIMPLE EXPLANATION:
│
├── Like a PHOTOCOPIER for websites
├── SET takes a snapshot of the real website
├── Creates an IDENTICAL copy
├── Hosts it on attacker's machine
├── Only difference: the URL in address bar
│
└── WHAT GETS CLONED:
    ├── ✅ Visual appearance (colors, logos, layout)
    ├── ✅ Form fields (username, password boxes)
    ├── ✅ Buttons (login, submit)
    ├── ❌ Backend functionality
    └── ❌ Actual authentication
```

---

## 🛡️ DEFENSE CHEATSHEET

### How to Protect Against Social Engineering
```
FOR INDIVIDUALS:
│
├── ✅ ALWAYS check the URL before entering credentials
├── ✅ Hover over links before clicking
├── ✅ Use browser extensions (Netcraft, etc.)
├── ✅ Enable two-factor authentication (2FA)
├── ✅ Never share passwords via email
├── ✅ Be suspicious of urgent requests
├── ✅ Verify unusual requests through separate channel
├── ✅ Keep browser and extensions updated
└── ✅ Report suspicious emails

FOR ORGANIZATIONS:
│
├── ✅ Regular security awareness training
├── ✅ Simulated phishing exercises
├── ✅ Email filtering and scanning
├── ✅ Implement DMARC/DKIM/SPF for email
├── ✅ Clear security policies
├── ✅ Incident reporting procedures
├── ✅ Restrict access to sensitive information
└── ✅ Regular security audits
```

---

## 🧩 HOW ALL THREE LABS CONNECT

```
COMPLETE SOCIAL ENGINEERING ATTACK CHAIN:
│
├── LAB 3: PREPARE THE ATTACK
│   ├── Use ChatGPT to craft convincing phishing email
│   ├── Create multiple versions
│   ├── Impersonate known contacts
│   └── Polish language and urgency
│
├── LAB 1: EXECUTE THE ATTACK
│   ├── Clone target website using SET
│   ├── Host fake site on attacker machine
│   ├── Embed link in crafted email
│   ├── Send to victim
│   ├── Victim clicks link → enters credentials
│   └── Attacker captures credentials
│
└── LAB 2: DEFEND AGAINST THE ATTACK
    ├── Install Netcraft Extension
    ├── Check suspicious sites before entering data
    ├── Get warnings about phishing sites
    └── Report phishing attempts

ATTACKER PATH:    AI Crafting → SET Cloning → Phishing Email → Credential Theft
DEFENDER PATH:    Awareness → Netcraft → Verify URLs → Report Phishing
```

---

## ⚠️ IMPORTANT REMINDERS

```
1. Social engineering targets PEOPLE not technology
2. SET menu path: 1 → 2 → 3 → 2 (for credential harvesting)
3. Cloned sites look IDENTICAL but have DIFFERENT URLs
4. HTTP sends credentials in PLAIN TEXT
5. Netcraft BLOCKS known phishing sites automatically
6. AI makes phishing emails MORE convincing
7. ALWAYS get authorization before pen testing
8. Two-factor authentication DEFEATS most credential harvesting
9. URL checking is the #1 defense for users
10. Employee training is the #1 defense for organizations
```

---

## 🔑 REMEMBER THESE FOREVER

```
├── Social engineering = Hacking HUMANS not computers
├── SET = #1 tool for social engineering pen testing
├── Credential Harvester = Fake website that steals logins
├── Netcraft = Browser guard against phishing
├── ChatGPT = Can create very convincing fake emails
├── Phishing = Fake email with malicious link
├── The WEAKEST LINK in security is always PEOPLE
├── URGENCY in an email = RED FLAG
├── Different URL in address bar = FAKE SITE
└── When in doubt, DON'T CLICK
```