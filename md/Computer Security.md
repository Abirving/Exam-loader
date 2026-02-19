### Computer Security & Cryptography - National Exit Exam Prep Materials
**Theme:** **Networking & Security** (Blueprint Theme 3)

---

### **Strategic Summaries**

**Chapter 1: Basic Concepts (CIA Triad & Threats)**
*   **Core Competency:** Understanding the fundamental goals of security and the nature of attacks.
*   **Summary:** Security is defined by the **CIA Triad**:
    *   **Confidentiality:** Preventing unauthorized disclosure (Encryption, Steganography).
    *   **Integrity:** Preventing unauthorized modification (Hashing, Checksums).
    *   **Availability:** Ensuring authorized access when needed (Redundancy, RAID).
    *   *Extended CIA:* **Non-repudiation** (Sender cannot deny sending, achieved via Digital Signatures).
*   **Attacks:**
    *   **Passive:** Eavesdropping/Traffic Analysis (Threatens Confidentiality). Hard to detect.
    *   **Active:** Masquerade, Replay, Modification, DoS (Threatens Integrity/Availability). Easier to detect, harder to prevent.
*   **Exit Exam Tip:** Memorize the mapping: Interception -> Confidentiality; Modification -> Integrity; Interruption -> Availability.

**Chapter 2: Computer Threats & Malware**
*   **Core Competency:** Distinguishing between malware types based on propagation and payload methods.
*   **Summary:**
    *   **Virus:** Requires a **host** program and human action to propagate.
    *   **Worm:** **Self-replicating** standalone program; consumes network bandwidth (e.g., Morris Worm).
    *   **Trojan:** Disguised as legitimate software; creates **Backdoors** (does not replicate).
    *   **Logic Bomb:** Code triggered by a specific **event** or **time** (e.g., deleting DB if admin is fired).
    *   **Ransomware:** Encrypts data and demands payment (Availability attack).
*   **Exit Exam Tip:** If the scenario mentions "network congestion" without file corruption, it's likely a **Worm**. If it mentions "triggering on a specific date," it's a **Logic Bomb**.

**Chapter 3: Cryptography (High Yield)**
*   **Core Competency:** Selecting the right algorithm for the right goal (Speed vs. Security) and understanding Key Management.
*   **Summary:**
    *   **Symmetric (Private Key):** Same key for Encrypt/Decrypt. Fast. Used for *bulk data*.
        *   *Algos:* DES (obsolete, 56-bit), 3DES, AES (Standard, 128/192/256-bit), RC4 (Stream).
        *   *Problem:* Key Distribution (n(n-1)/2 keys needed).
    *   **Asymmetric (Public Key):** Two keys (Public to encrypt, Private to decrypt). Slow. Used for *Key Exchange* and *Digital Signatures*.
        *   *Algos:* RSA (based on factoring large primes), ECC (efficient for mobile), ElGamal.
    *   **Hashing:** One-way function. Ensures **Integrity**. (MD5, SHA).
    *   **Digital Signature:** Hash(Message) + Encrypt with **Sender's Private Key**. Provides Integrity + Non-Repudiation.
*   **Exit Exam Tip:** Remember: To send a *confidential* message to Bob, encrypt with **Bob's Public Key**. To *sign* a message, encrypt with **Your Private Key**.

**Chapter 4: Network Security & Controls**
*   **Core Competency:** Layered defense mechanisms (Firewalls, IDS, VPNs).
*   **Summary:**
    *   **Firewalls:**
        *   *Packet Filtering:* Layer 3/4. Looks at IP/Port. Stateless. Fast but low security.
        *   *Stateful Inspection:* Tracks the "state" of connection (SYN, ACK). Blocks unsolicited incoming packets.
        *   *Application Proxy:* Layer 7. Deep inspection. Slowest but most secure.
    *   **IDS (Intrusion Detection):**
        *   *Signature-based:* Matches known patterns (Anti-virus approach). Fails against zero-day attacks.
        *   *Heuristic/Anomaly:* Detects deviation from "baseline" behavior. High false positives.
    *   **VPN:** Uses **Tunneling** (encapsulation) + Encryption (IPSec/SSL) to secure WANs.
*   **Exit Exam Tip:** A firewall is "prevention"; an IDS is "detection." If a question asks about "stopping" an attack in real-time, the answer is IPS (Intrusion Prevention System) or Firewall, not passive IDS.

**Chapter 5: Authentication & Access Control**
*   **Core Competency:** Verifying identity and managing permissions.
*   **Summary:**
    *   **Factors:** Knowledge (Password), Possession (Token/Card), Inherence (Biometrics).
    *   **Biometrics:** **False Acceptance Rate (FAR)** is a security risk; **False Rejection Rate (FRR)** is a usability issue. The **Crossover Error Rate (CER)** measures accuracy (lower is better).
    *   **Models:**
        *   **DAC (Discretionary):** Owner decides access (Windows file permissions). Flexible but weak.
        *   **MAC (Mandatory):** OS/Admin decides based on Labels (Top Secret, Confidential). Military use. Most secure.
        *   **RBAC (Role-Based):** Access based on job function. Best for large corps.
*   **Exit Exam Tip:** **RBAC** is the standard for corporate environments (high turnover). **MAC** is for high-security government systems.

**Chapter 6: Risk Management**
*   **Core Competency:** Quantifying risk to make business decisions.
*   **Summary:**
    *   **Risk = Threat x Vulnerability.**
    *   **Qualitative:** Subjective (Low, Medium, High). Uses Risk Matrix.
    *   **Quantitative:** Objective (Numbers/$$$).
    *   **Strategies:** Avoid, Transfer (Insurance), Mitigate (Controls), Accept.
*   **Exit Exam Tip:** If the question asks for "Annual Loss Expectancy (ALE)" or dollar values, it is **Quantitative**.

---

### **Mock Exit Exam (N=100)**

**Section 1: Basic Concepts & Threats**
1.  A system administrator implements a RAID configuration to ensure data remains accessible even if a hard drive fails. Which element of the CIA triad is this addressing?
    *   A. Confidentiality
    *   B. Integrity
    *   C. Availability
    *   D. Non-repudiation
2.  An attacker intercepts a message, modifies the account number in a banking transaction, and forwards it to the bank. This is an attack on:
    *   A. Confidentiality
    *   B. Integrity
    *   C. Availability
    *   D. Authenticity
3.  Which of the following is considered a **passive** attack?
    *   A. Traffic Analysis
    *   B. Masquerade
    *   C. Replay
    *   D. Denial of Service
4.  A malicious program disguises itself as a legitimate game. Once installed, it opens a port for a hacker to control the system remotely. This is a:
    *   A. Worm
    *   B. Trojan Horse
    *   C. Virus
    *   D. Logic Bomb
5.  What is the primary difference between a Virus and a Worm?
    *   A. A virus encrypts data; a worm deletes it.
    *   B. A virus requires a host program; a worm is standalone.
    *   C. A virus replicates across networks; a worm stays local.
    *   D. A virus is harmless; a worm is malicious.
6.  An employee is fired. Three weeks later, the company database is automatically deleted. This was likely caused by a:
    *   A. Rootkit
    *   B. Logic Bomb
    *   C. Spyware
    *   D. Worm
7.  Which attack involves sending an overwhelming amount of traffic to a target server from multiple compromised devices (botnet)?
    *   A. DoS
    *   B. DDoS
    *   C. Phishing
    *   D. SQL Injection
8.  A hacker performs a "Smurf Attack." This exploits which protocol to flood the victim?
    *   A. TCP
    *   B. HTTP
    *   C. ICMP (Ping Broadcast)
    *   D. SMTP
9.  Which term describes the weakness in a system that allows a threat to cause harm?
    *   A. Risk
    *   B. Asset
    *   C. Vulnerability
    *   D. Exploit
10. An attacker gathers information about a network by examining the physical items in a company's trash bin. This is called:
    *   A. Phishing
    *   B. Dumpster Diving
    *   C. Shoulder Surfing
    *   D. Snooping

**Section 2: Cryptography**
11. Which cipher uses a "sliding window" or "shift" of the alphabet (e.g., A becomes D)?
    *   A. Rail Fence
    *   B. Caesar Cipher
    *   C. AES
    *   D. RSA
12. Given the Caesar Cipher with a shift of 3, what is the ciphertext for "ABC"?
    *   A. XYZ
    *   B. BCD
    *   C. DEF
    *   D. GHI
13. Which of the following is a **Transposition** cipher?
    *   A. Caesar
    *   B. Vigenère
    *   C. Rail Fence
    *   D. Monoalphabetic
14. In a Columnar Transposition cipher with the keyword "HACK" (3 1 2 4), which column is read first?
    *   A. The column under H
    *   B. The column under A
    *   C. The column under C
    *   D. The column under K
15. What is the main advantage of Symmetric encryption over Asymmetric encryption?
    *   A. Scalability
    *   B. Key Distribution
    *   C. Speed (Computational Efficiency)
    *   D. Non-repudiation
16. Which algorithm is a Block Cipher that became the US standard replacing DES?
    *   A. RC4
    *   B. RSA
    *   C. AES
    *   D. MD5
17. A Stream Cipher operates by:
    *   A. Encrypting fixed-size blocks of data.
    *   B. Encrypting data bit-by-bit or byte-by-byte.
    *   C. Using two different keys.
    *   D. Hashing the message first.
18. In Public Key Infrastructure (PKI), if Alice wants to send a confidential message to Bob, she encrypts it with:
    *   A. Alice's Public Key
    *   B. Alice's Private Key
    *   C. Bob's Public Key
    *   D. Bob's Private Key
19. In RSA, the security relies on the computational difficulty of:
    *   A. Discrete Logarithms
    *   B. Factoring large prime numbers
    *   C. Elliptic Curves
    *   D. XOR operations
20. Which of the following provides **Integrity** but not Confidentiality?
    *   A. AES Encryption
    *   B. Hashing (e.g., SHA-256)
    *   C. RSA Encryption
    *   D. Diffie-Hellman
21. A Digital Signature provides:
    *   A. Confidentiality only
    *   B. Availability only
    *   C. Authenticity, Integrity, and Non-repudiation
    *   D. Encryption of the entire message body
22. To create a Digital Signature, the sender encrypts the message digest (hash) with:
    *   A. The Sender's Private Key
    *   B. The Sender's Public Key
    *   C. The Receiver's Public Key
    *   D. The Receiver's Private Key
23. Which attack attempts to break encryption by trying every possible key combination?
    *   A. Brute Force
    *   B. Replay Attack
    *   C. Man-in-the-Middle
    *   D. Social Engineering
24. If 10 users want to communicate securely using Symmetric encryption, how many distinct keys are needed? (Formula: n(n-1)/2)
    *   A. 10
    *   B. 20
    *   C. 45
    *   D. 90
25. The "Man-in-the-Middle" attack is most effective against which key exchange protocol if no authentication is used?
    *   A. Kerberos
    *   B. Diffie-Hellman
    *   C. RSA with Certificates
    *   D. PGP

**Section 3: Network Security**
26. Which firewall type tracks the status of a connection (e.g., SYN, SYN-ACK, ACK) to allow returning traffic?
    *   A. Packet Filtering
    *   B. Stateful Inspection
    *   C. Circuit-level Gateway
    *   D. Stateless Filter
27. Where does a "Packet Filtering" firewall primarily operate in the OSI model?
    *   A. Application Layer (7)
    *   B. Network and Transport Layers (3 & 4)
    *   C. Physical Layer (1)
    *   D. Session Layer (5)
28. An Application Proxy Firewall is considered the most secure because:
    *   A. It is the fastest.
    *   B. It breaks the connection and inspects the payload at Layer 7.
    *   C. It ignores the payload.
    *   D. It only checks IP addresses.
29. Which device detects potential attacks by comparing network traffic against a database of known attack signatures?
    *   A. Heuristic IDS
    *   B. Signature-based IDS
    *   C. Packet Filter
    *   D. VPN Concentrator
30. The main drawback of a Signature-based IDS is:
    *   A. High false positives for normal traffic.
    *   B. It slows down the network significantly.
    *   C. It cannot detect new, unknown attacks (Zero-day).
    *   D. It cannot log events.
31. Which technology allows a secure, encrypted connection over an insecure public network (like the Internet)?
    *   A. VLAN
    *   B. VPN
    *   C. NAT
    *   D. DHCP
32. In a VPN, the process of encapsulating a packet within another packet is called:
    *   A. Tunneling
    *   B. Spoofing
    *   C. Hashing
    *   D. Phishing
33. Which protocol is commonly used to secure web traffic (HTTPS)?
    *   A. IPSec
    *   B. SSH
    *   C. TLS/SSL
    *   D. PGP
34. A hacker modifies the IP packet header to make it look like the traffic is coming from a trusted internal IP. This is:
    *   A. IP Spoofing
    *   B. SQL Injection
    *   C. Cross-Site Scripting
    *   D. Buffer Overflow
35. Which tool would a network administrator use to see *exactly* what data is passing through the wire (e.g., capturing passwords in plain text)?
    *   A. Port Scanner
    *   B. Packet Sniffer (e.g., Wireshark)
    *   C. Virus Scanner
    *   D. Firewall
36. What is the primary function of a DMZ (Demilitarized Zone) in a network?
    *   A. To store top-secret internal data.
    *   B. To expose public-facing servers (Web, Mail) while protecting the internal LAN.
    *   C. To encrypt all internal traffic.
    *   D. To bypass the firewall.
37. SSH (Secure Shell) is a secure replacement for which insecure protocol?
    *   A. HTTP
    *   B. Telnet
    *   C. SMTP
    *   D. DNS
38. Which attack focuses on exhausting the bandwidth or resources of a system?
    *   A. Spoofing
    *   B. DoS
    *   C. Sniffing
    *   D. Phishing
39. A "Ping of Death" attack involves:
    *   A. Sending oversized ICMP packets that crash the system upon reassembly.
    *   B. Sending thousands of small packets.
    *   C. Intercepting the ping reply.
    *   D. Encrypting the ping packet.
40. An IDS that establishes a "baseline" of normal traffic and alerts on deviations is:
    *   A. Signature-based
    *   B. Heuristic/Anomaly-based
    *   C. Rule-based
    *   D. Static

**Section 4: Authentication & Access Control**
41. Which of the following is an example of "Something you Are"?
    *   A. Password
    *   B. Smart Card
    *   C. Fingerprint
    *   D. PIN
42. "Something you Have" includes:
    *   A. Retinal Scan
    *   B. Passphrase
    *   C. Token device or Smart Card
    *   D. Voice recognition
43. Multifactor Authentication (MFA) requires:
    *   A. Two passwords.
    *   B. Two different instances of the same factor (e.g., two fingerprints).
    *   C. Elements from at least two different factor categories (e.g., Password + Token).
    *   D. A password that is 14 characters long.
44. In Biometrics, the "False Acceptance Rate" (FAR) refers to:
    *   A. Rejecting a valid user.
    *   B. Accepting an unauthorized user (Type II error).
    *   C. The speed of the scan.
    *   D. The cost of the scanner.
45. Which Biometric method is considered "Behavioral"?
    *   A. Fingerprint
    *   B. Iris Scan
    *   C. Keystroke Dynamics
    *   D. DNA
46. Which Access Control model allows the **creator/owner** of the file to determine permissions (e.g., Windows/Linux file permissions)?
    *   A. MAC (Mandatory Access Control)
    *   B. DAC (Discretionary Access Control)
    *   C. RBAC (Role-Based Access Control)
    *   D. ABAC (Attribute-Based Access Control)
47. Which Access Control model is most appropriate for a military environment requiring high security with labels like "Top Secret"?
    *   A. DAC
    *   B. MAC
    *   C. RBAC
    *   D. Rule-Based
48. In RBAC, permissions are assigned to:
    *   A. Individual users directly.
    *   B. Roles, and users are assigned to roles.
    *   C. The creator of the file.
    *   D. The operating system kernel.
49. Which of the following is a vulnerability of simple passwords?
    *   A. They are hard to guess.
    *   B. They are susceptible to Dictionary Attacks.
    *   C. They require special hardware.
    *   D. They cannot be shared.
50. What is a "Salt" in the context of password storage?
    *   A. A random value added to a password before hashing to prevent Rainbow Table attacks.
    *   B. The encryption key used to store the password.
    *   C. A specialized firewall rule.
    *   D. The expiration date of the password.

**Section 5: Administering Security & Cyber Threats**
51. "Phishing" differs from "Spear Phishing" because:
    *   A. Phishing targets specific individuals; Spear Phishing is broad.
    *   B. Phishing is broad/generic; Spear Phishing targets specific individuals/companies.
    *   C. Phishing uses phone calls; Spear Phishing uses email.
    *   D. There is no difference.
52. An attacker calls a helpdesk employee pretending to be the CEO and asks for a password reset. This is an example of:
    *   A. Hacking
    *   B. Social Engineering
    *   C. SQL Injection
    *   D. Malware
53. SQL Injection attacks target:
    *   A. Network Routers
    *   B. Database-driven applications.
    *   C. Firewalls.
    *   D. Email servers.
54. Input Validation is a primary defense against:
    *   A. Denial of Service
    *   B. SQL Injection and XSS
    *   C. Packet Sniffing
    *   D. Brute Force
55. Risk Analysis that assigns monetary values (e.g., Annual Loss Expectancy in dollars) is:
    *   A. Qualitative
    *   B. Quantitative
    *   C. Hybrid
    *   D. Deductive
56. Risk Analysis that uses subjective ratings (Low, Medium, High) is:
    *   A. Qualitative
    *   B. Quantitative
    *   C. Statistical
    *   D. Binary
57. The formula for Risk is often defined as:
    *   A. Asset + Threat
    *   B. Vulnerability / Control
    *   C. Threat x Vulnerability
    *   D. Attack + Consequence
58. Buying cyber-insurance is an example of which Risk Strategy?
    *   A. Risk Avoidance
    *   B. Risk Mitigation
    *   C. Risk Transfer
    *   D. Risk Acceptance
59. Implementing a firewall to lower the likelihood of an attack is:
    *   A. Risk Transfer
    *   B. Risk Mitigation
    *   C. Risk Acceptance
    *   D. Risk Avoidance
60. A "Zero-Day" exploit refers to:
    *   A. An attack that occurs at midnight.
    *   B. An attack taking advantage of a vulnerability known only to the attacker (vendor has 0 days to fix it).
    *   C. A virus that deletes data instantly.
    *   D. An attack that lasts for 24 hours.

**Section 6: Comprehensive & Scenario-Based**
61. You receive an email claiming you won a lottery, asking for your bank details. The sender address looks slightly misspelled. This is:
    *   A. A Trojan
    *   B. Phishing
    *   C. Logic Bomb
    *   D. Ransomware
62. Which protocol ensures that a sender cannot deny having sent a message?
    *   A. UDP
    *   B. HTTP
    *   C. Digital Signature (Non-repudiation)
    *   D. Symmetric Encryption
63. To secure a wireless network (Wi-Fi) against eavesdropping, you should use:
    *   A. WEP (Wired Equivalent Privacy)
    *   B. WPA3
    *   C. MAC Filtering only
    *   D. Hiding the SSID only
64. An attacker injects malicious code into a website's comment section. When other users view the comment, the code executes in their browser. This is:
    *   A. SQL Injection
    *   B. Cross-Site Scripting (XSS)
    *   C. Buffer Overflow
    *   D. DoS
65. What is the first step in the Risk Analysis process?
    *   A. Implement controls
    *   B. Identify Assets and their value
    *   C. Calculate ALE
    *   D. Buy insurance
66. Which type of hacker breaks into systems for non-malicious reasons (e.g., to test security) and with permission?
    *   A. Black Hat
    *   B. White Hat
    *   C. Grey Hat
    *   D. Script Kiddie
67. Which malware type is often used to create a "Botnet" for DDoS attacks?
    *   A. Ransomware
    *   B. Rootkit
    *   C. Spyware
    *   D. Bot/Zombie (often installed via Worm/Trojan)
68. When a user swipes a badge (card) and enters a PIN to enter a server room, this is:
    *   A. Single Factor Authentication
    *   B. Two Factor Authentication (2FA)
    *   C. Biometric Authentication
    *   D. Three Factor Authentication
69. "Security through Obscurity" (e.g., hiding a password under a keyboard) is considered:
    *   A. A best practice
    *   B. A strong security control
    *   C. A poor security practice
    *   D. A form of encryption
70. Which of the following is a physical security control?
    *   A. Firewall
    *   B. ACL
    *   C. Encryption
    *   D. Security Guard/Locks
71. A "Rainbow Table" is used to speed up:
    *   A. Encryption
    *   B. Password Cracking (reversing hashes)
    *   C. Firewall filtering
    *   D. Data backup
72. Which cryptographic concept ensures that a small change in the input results in a massive change in the output hash (Avalanche Effect)?
    *   A. Collision
    *   B. Diffusion
    *   C. Confusion
    *   D. Redundancy
73. Which network attack interrupts the TCP 3-Way Handshake by sending many SYN packets but never the final ACK?
    *   A. Ping of Death
    *   B. SYN Flood
    *   C. Smurf Attack
    *   D. Buffer Overflow
74. Why is MD5 no longer recommended for critical security?
    *   A. It is too slow.
    *   B. It is vulnerable to Collision Attacks.
    *   C. It requires a private key.
    *   D. It uses too much CPU.
75. HTTPS uses which port by default?
    *   A. 80
    *   B. 21
    *   C. 443
    *   D. 25
76. If a system fails, it should fail to a safe state (e.g., firewall blocks all traffic). This principle is:
    *   A. Fail-Safe
    *   B. Fail-Open
    *   C. Least Privilege
    *   D. Separation of Duties
77. Granting a user only the access rights necessary to perform their job is known as:
    *   A. Defense in Depth
    *   B. Principle of Least Privilege
    *   C. Security through Obscurity
    *   D. Separation of Duties
78. A "Grey Hat" hacker:
    *   A. Always has permission.
    *   B. Is purely malicious.
    *   C. May violate laws/ethics to find vulnerabilities but usually without malicious intent.
    *   D. Works for the government only.
79. Which encryption standard is used in WPA2 (Wi-Fi)?
    *   A. DES
    *   B. AES
    *   C. RSA
    *   D. Caesar
80. What is the purpose of a "Nonce" in cryptography?
    *   A. To ensure a key is long enough.
    *   B. A number used once to prevent Replay Attacks.
    *   C. To speed up hashing.
    *   D. To compress data.
81. Which layer of the OSI model involves IP Addressing (Source/Dest IP)?
    *   A. Data Link (Layer 2)
    *   B. Network (Layer 3)
    *   C. Transport (Layer 4)
    *   D. Session (Layer 5)
82. A VPN Concentrator is typically placed:
    *   A. Inside the internal LAN.
    *   B. At the network perimeter (Edge).
    *   C. On every client machine.
    *   D. Offline.
83. Which of the following is NOT a characteristic of a secure hash function?
    *   A. One-way (Irreversible)
    *   B. Fixed length output
    *   C. Collision resistant
    *   D. Reversible
84. Steganography differs from Encryption because:
    *   A. Steganography hides the existence of the message; Encryption hides the meaning.
    *   B. Steganography is math-based; Encryption is picture-based.
    *   C. Encryption is older.
    *   D. Steganography is only for spies.
85. A "Dictionary Attack" works by:
    *   A. Trying every possible combination of characters.
    *   B. Using a list of likely words/passwords.
    *   C. Asking the user for the password.
    *   D. Exploiting a buffer overflow.
86. In the context of disaster recovery, RTO stands for:
    *   A. Recovery Time Objective
    *   B. Real Time Operations
    *   C. Risk Tolerance Option
    *   D. Recovery Total Output
87. Which of the following is an Administrative Control?
    *   A. Fire extinguisher
    *   B. Security Policy and Training
    *   C. Firewall
    *   D. Smart Card
88. What is the main function of a Certificate Authority (CA)?
    *   A. To encrypt data.
    *   B. To issue and verify Digital Certificates (binding public keys to identities).
    *   C. To act as a firewall.
    *   D. To store passwords.
89. ElGamal encryption is based on the difficulty of:
    *   A. Factoring primes.
    *   B. Discrete Logarithms.
    *   C. Elliptic Curves.
    *   D. Knapsack problem.
90. If a firewall rule says "Deny All" at the end of the list, this is an example of:
    *   A. Implicit Deny.
    *   B. Explicit Allow.
    *   C. Stateful Inspection.
    *   D. Port Forwarding.
91. Which threat involves an attacker sitting between a user and a Wi-Fi hotspot to intercept data?
    *   A. Evil Twin / MITM
    *   B. Phishing
    *   C. Logic Bomb
    *   D. Bluejacking
92. Biometric "Crossover Error Rate" (CER) is the point where:
    *   A. FAR equals FRR.
    *   B. The system fails.
    *   C. Speed equals Cost.
    *   D. Security is lowest.
93. A "Buffer Overflow" occurs when:
    *   A. A disk is full.
    *   B. A program writes more data to a block of memory than the buffer is allocated to hold.
    *   C. A network cable is unplugged.
    *   D. A user forgets their password.
94. Which of the following is an example of an Integrity check?
    *   A. Checksum / Parity Bit
    *   B. VPN Tunnel
    *   C. Password Masking
    *   D. Screen Saver lock
95. In Asymmetric encryption, what is used to **Decrypt** a message sent to you?
    *   A. Sender's Public Key
    *   B. Sender's Private Key
    *   C. Your Public Key
    *   D. Your Private Key
96. The "Morris Worm" was significant because:
    *   A. It was the first ransomware.
    *   B. It was one of the first worms to spread via the Internet.
    *   C. It destroyed all data on infected machines.
    *   D. It targeted mobile phones.
97. Adware is typically classified as:
    *   A. A high-level threat.
    *   B. A nuisance or Potentially Unwanted Program (PUP).
    *   C. A form of ransomware.
    *   D. A rootkit.
98. Which access control method uses labels such as "Unclassified", "Secret", "Top Secret"?
    *   A. RBAC
    *   B. DAC
    *   C. MAC
    *   D. List-based
99. A "Rootkit" is designed to:
    *   A. Encrypt files for ransom.
    *   B. Maintain persistent, hidden administrative access to a computer.
    *   C. Flood a network.
    *   D. Steal credit card numbers via a fake website.
100. The primary goal of "Penetration Testing" is to:
    *   A. Punish employees who make mistakes.
    *   B. Simulate an attack to identify vulnerabilities before hackers do.
    *   C. Install a firewall.
    *   D. Train users on phishing.

---
