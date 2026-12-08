# Cybersecurity — Exam Revision Notes (15 Important Questions)

> **Tip:** Click any arrow (`▸`) below to expand or collapse the answer while revising!

---

- ▸ **1. What is the CIA Triad?**
  The **CIA Triad** is the foundational security model used to guide cybersecurity policies and protect sensitive data inside an organization. It stands for three core principles:
  * **Confidentiality:** Ensures sensitive data is accessible **only to authorized users** and kept secret from unauthorized individuals (e.g., via encryption, passwords, access controls).
  * **Integrity:** Ensures data remains **accurate, complete, and unaltered** during storage and transmission (e.g., via hashing, digital signatures, checksums).
  * **Availability:** Ensures systems, networks, and data are **reliably accessible** whenever authorized users need them (e.g., via backups, DDoS protection, redundant servers).
  * 💡 **Memory Trick:** **C** = Keep it **C**losed/Secret; **I** = Keep it **I**ntact; **A** = Keep it **A**ccessible.

- ▸ **2. What is SQL Injection (SQLi)?**
  **SQL Injection** is a web security vulnerability where an attacker inserts (injects) malicious **SQL commands** into an application's input fields (such as a login box or search bar) to manipulate the backend database.
  * **Impact:** Attackers can bypass authentication, read sensitive user data, modify or delete database records, or take full control of the database server.
  * **Example:** Entering `' OR '1'='1` in a password field to trick the query into always evaluating as `TRUE`.
  * **Prevention:** Use **Parameterized Queries (Prepared Statements)**, strict input validation, and the Principle of Least Privilege for database accounts.

- ▸ **3. Define DNS (Domain Name System).**
  **DNS (Domain Name System)** is the hierarchical, decentralized naming system of the internet—often called the **"Phonebook of the Internet."**
  * **Function:** It translates human-readable domain names (like `www.google.com`) into machine-readable numerical **IP addresses** (like `142.250.190.46`) so browsers can locate and load web servers.
  * **Security Relevance:** Because DNS is critical for routing traffic, attackers target it using **DNS Spoofing (Cache Poisoning)** to redirect users to fake phishing websites; **DNSSEC** helps protect against this.

- ▸ **4. What is a Firewall?**
  A **Firewall** is a network security device or software application that monitors and controls incoming and outgoing network traffic based on a set of **predefined security rules**.
  * **Purpose:** Acts as a protective barrier between a trusted internal network and untrusted external networks (such as the Internet).
  * **Main Types:**
    1. **Packet-Filtering Firewall:** Inspects packet headers (source/destination IP, port, protocol).
    2. **Stateful Inspection Firewall:** Tracks the state of active network connections.
    3. **Next-Generation Firewall (NGFW):** Performs deep packet inspection (DPI), intrusion prevention, and application-level filtering.

- ▸ **5. What are the Elements (Pillars) of Cybersecurity?**
  *(Note: "Animate" in your question list is a common OCR typo for **Elements** of Cybersecurity.)*
  A complete cybersecurity strategy protects an organization across **6 core elements**:
  1. **Network Security:** Protecting internal networks from unauthorized access and intrusions (firewalls, IDS/IPS, VPNs).
  2. **Application Security:** Keeping software and web apps free from vulnerabilities (secure coding, patching, WAF).
  3. **Information / Data Security:** Protecting the confidentiality and integrity of data at rest and in transit (encryption, DLP).
  4. **Endpoint Security:** Securing end-user devices like laptops, phones, and servers (antivirus, EDR).
  5. **Identity & Access Management (IAM):** Verifying user identities and restricting access permissions (MFA, RBAC).
  6. **Operational Security & Disaster Recovery:** Policies, employee awareness training, incident response, and data backups to recover quickly after an attack.

- ▸ **6. What is a VPN (Virtual Private Network)?**
  A **VPN (Virtual Private Network)** is a security technology that creates a **secure, encrypted tunnel** over an untrusted public network (like the Internet or public Wi-Fi).
  * **How it works:**
    * **Encryption:** Scrambles all data transmitted between your device and the VPN server so hackers or ISPs cannot read it.
    * **IP Masking:** Hides your real IP address and location by routing your traffic through a remote VPN server.
  * **Common Protocols:** OpenVPN, WireGuard, IPsec.

- ▸ **7. Explain the Email Communication Process.**
  Sending and receiving an email involves a step-by-step client-server workflow using standard network protocols:
  1. **Composition & Submission:** The sender writes an email in an Email Client (MUA) and clicks Send. The client forwards it to the sender's outgoing mail server using **SMTP** (Simple Mail Transfer Protocol).
  2. **DNS Lookup:** The sender's SMTP server queries **DNS (MX Record)** to find the IP address of the recipient's mail server.
  3. **Server-to-Server Transfer:** The sender's SMTP server transfers the message across the internet to the recipient's incoming mail server via **SMTP**.
  4. **Storage & Retrieval:** The recipient's mail server stores the message in the user's mailbox. The recipient downloads or views it using **IMAP** (syncs across devices) or **POP3** (downloads locally).

- ▸ **8. Difference between Active and Passive Cyber Attacks**

  | Feature | Active Attack | Passive Attack |
  | :--- | :--- | :--- |
  | **Definition** | Attacker actively alters system resources, injects malicious data, or disrupts services. | Attacker silently monitors, eavesdrops, or steals data without modifying anything. |
  | **Impact on Data** | Compromises **Integrity** and **Availability**. | Compromises **Confidentiality**. |
  | **Detection** | Easier to detect because system behavior or files change noticeably. | Very hard to detect because no system changes occur. |
  | **Defense Focus** | **Detection and recovery** (Firewalls, IDS/IPS, backups). | **Prevention** (Strong encryption, VPNs). |
  | **Examples** | DDoS, Ransomware, SQL Injection, session hijacking. | Packet sniffing, wiretapping, traffic analysis. |

- ▸ **9. Difference between Plaintext and Cleartext**

  | Feature | Plaintext | Cleartext |
  | :--- | :--- | :--- |
  | **Definition** | Unencrypted input data meant to be fed into a cryptographic algorithm (cipher) to produce ciphertext. | Any data stored or transmitted in an unencrypted, human-readable form without cryptographic protection. |
  | **Context** | Used specifically in **cryptography** (Plaintext $\rightarrow$ Encryption $\rightarrow$ Ciphertext). | Used in **networking and storage** (e.g., sending passwords over HTTP instead of HTTPS). |
  | **Security Implication** | Normal starting state before encryption is applied. | Represents a security vulnerability when sensitive data is sent or stored unprotected. |

- ▸ **10. What is the CIA Triad and how do you implement it in a Network Architecture?**
  The **CIA Triad** (**Confidentiality, Integrity, Availability**) is the core security framework for protecting information systems. It is implemented across a network architecture as follows:
  * **Implementing Confidentiality:**
    * Use **TLS/HTTPS** and **VPNs (IPsec)** to encrypt data in transit.
    * Use **Network Segmentation (VLANs)**, **Firewalls**, and **Access Control Lists (ACLs)** with **MFA** so unauthorized users cannot reach sensitive subnets.
  * **Implementing Integrity:**
    * Use **Cryptographic Hashing (SHA-256)**, **HMAC**, and **Digital Signatures** to verify that packets and files have not been tampered with.
    * Deploy **Intrusion Prevention Systems (IPS)** and **File Integrity Monitoring (FIM)** to block unauthorized modifications.
  * **Implementing Availability:**
    * Use **Load Balancers**, **Redundant Servers/Links (Failover)**, and **RAID** storage to eliminate single points of failure.
    * Deploy **DDoS Mitigation** services and automated **Offsite Backups** to ensure continuous uptime.

- ▸ **11. How can Identity Theft be prevented?**
  **Identity Theft** occurs when a criminal steals personal information (passwords, Aadhaar/SSN, credit card numbers) to impersonate a victim. Key prevention methods include:
  1. **Enable Multi-Factor Authentication (MFA):** Require a second verification step (OTP, authenticator app, or hardware key) beyond just a password.
  2. **Use Strong, Unique Passwords:** Use a password manager so one leaked password does not compromise other accounts.
  3. **Beware of Phishing:** Verify sender addresses and never click suspicious links asking for login or banking details.
  4. **Secure Network Connections:** Avoid entering sensitive credentials on unsecured public Wi-Fi without a **VPN**, and ensure websites use **HTTPS**.
  5. **Keep Software Updated & Limit Sharing:** Regularly patch devices against malware and avoid oversharing personal details (birthdates, phone numbers) on public social media.

- ▸ **12. How do you prevent a Man-in-the-Middle (MITM) Attack?**
  A **MITM Attack** happens when an attacker secretly intercepts and possibly alters communication between two parties. Prevention strategies include:
  1. **Enforce End-to-End Encryption (HTTPS / TLS):** Encrypts web traffic so intercepted packets cannot be read or modified.
  2. **Use a Trusted VPN:** Encrypts all device traffic when connected to public or untrusted Wi-Fi networks.
  3. **Implement HSTS & Certificate Pinning:** Forces browsers to use secure HTTPS connections and rejects forged SSL/TLS certificates.
  4. **Secure Wi-Fi & ARP Inspection:** Use **WPA3** encryption on wireless routers and enable **Dynamic ARP Inspection (DAI)** on network switches to block ARP spoofing.
  5. **DNSSEC:** Prevents attackers from redirecting traffic via DNS spoofing.

- ▸ **13. What is Spoofing?**
  **Spoofing** is a cyberattack technique in which an attacker **disguises their identity** by falsifying data to appear as a trusted source, device, or user in order to gain unauthorized access or steal information.
  * **Common Types of Spoofing:**
    * **IP Spoofing:** Forging the source IP address in packet headers to hide identity or bypass firewall filters.
    * **Email Spoofing:** Faking the "From" address in an email to trick victims into thinking it came from a bank, boss, or trusted brand.
    * **DNS Spoofing:** Corrupting DNS records to redirect users from a legitimate website to a malicious clone.
    * **ARP / MAC Spoofing:** Sending fake ARP messages on a LAN to link the attacker's MAC address with a legitimate IP address (often used to launch MITM attacks).

- ▸ **14. What is a Distributed Denial of Service (DDoS) Attack?**
  A **DDoS (Distributed Denial of Service) Attack** is a malicious attempt to disrupt the normal traffic of a targeted server, service, or network by **overwhelming it with a flood of internet traffic** from multiple compromised systems simultaneously.
  * **How it works:**
    * The attacker infects thousands of internet-connected devices (computers, IoT cameras, routers) with malware to create a remotely controlled network called a **Botnet**.
    * On command, all bots send massive requests to the target server at once, exhausting its bandwidth, CPU, or memory so legitimate users cannot access the service.
  * **Mitigation:** Traffic filtering via **Web Application Firewalls (WAF)**, rate limiting, Anycast network routing, and cloud DDoS protection (e.g., Cloudflare).

- ▸ **15. Difference between Hashing and Encryption**

  | Feature | Hashing | Encryption |
  | :--- | :--- | :--- |
  | **Direction** | **One-way** process (cannot be reversed to get original data). | **Two-way** process (encrypted ciphertext can be decrypted back to plaintext). |
  | **Key Usage** | Does **not** use a key. | Requires a **cryptographic key** (Symmetric or Asymmetric). |
  | **Output Length** | Always produces a **fixed-length** digest regardless of input size (e.g., SHA-256 = 256 bits). | Output length **varies** based on the size of the input data. |
  | **Primary Goal** | Verifies **Data Integrity** and stores passwords securely. | Protects **Data Confidentiality** during storage or transmission. |
  | **Examples** | SHA-256, SHA-3, MD5, bcrypt. | AES, RSA, DES, Blowfish. |