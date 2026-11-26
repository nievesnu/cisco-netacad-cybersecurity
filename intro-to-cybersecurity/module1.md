## Module 1: Introduction to Cybersecurity

### What is Cybersecurity?

> An ongoing effort to protect individuals, organizations, and governments from digital attacks.

- How can hackers access your personal data? Through Medical records, Educational records & Employment and financial records.

### What do hackers want?

**Example (Phishing Attack):**  
A phishing scam targeted users of an online bank. Victims received an email that looked like a real notification warning of "suspicious activity" and asked them to click a link to verify their identity.  
The link led to a **fake login page**. When users entered their credentials, attackers stole the data and accessed their accounts.

### Identity Theft (is not a joke, Jim):
- Used to incur high medical bills (especially in systems without universal healthcare).
- Used to steal money or take out loans under another person’s name.

### Who else wants my data?
- **ISPs (Internet Service Providers):** Track your online activity and may sell it to advertisers.
- **Advertisers:** Use online habits and preferences for targeted ads.
- **Search engines & social media:** Collect gender, location, phone number, ideologies, etc.
- **Websites:** Use cookies to track and sell user data trails.


### Types of Organizational Data

- **Traditional:** Transactional data, intellectual property, financial data  
- **IoT:** Devices connected to the internet that collect and share data  

### The Security Cube (3D Framework)

#### CIA Triad – Core Principles of Cybersecurity:

- **Confidentiality:** Encryption, identity proofing, two-factor authentication  
- **Integrity:** Use of hash functions or checksums  
- **Availability:** Hardware maintenance, updates, backups  

#### Data States:

- **Data in process:** Actively being used (e.g., updating a database)  
- **Data at rest:** Stored on disk or memory  
- **Data in transit:** Moving between systems or networks  

### Protection Measures:

- **People:** Awareness, training, education  
- **Technology:** Firewalls, antivirus, secure hardware  
- **Policies and Procedures:** Rules and frameworks to govern access and response


### Data Security Breaches – Examples

- **Persirai Botnet:** Exploited IoT cameras via open ports for DDoS attacks  
- **Equifax Breach:** US credit reporting agency compromised due to web exploit  

### Consequences of Security Breaches

- **Reputational Damage:** Loss of trust, compensation, slow recovery  
- **Vandalism:** Inserting false info (e.g., fake phone number on website)  
- **Theft:** Personal data used for fraud or identity theft  
- **Loss of Revenue:** Direct financial impact and business disruption  
- **Damaged Intellectual Property:** Leaked trade secrets hurt competitiveness  



**Practical Case 1**: 
- Data: Massive data breach in an hotel chain the hackers couldn´t access account or financial info.
- Vulnerability: hackers gained access via customer database by using employees login details
- Result: personal data of more than three million guests stolen (names, emails, phone numbers).

**Practical Case 2**: 
- Data: client information badly managed, useful for phishing, malware and fraud
- Vulnerability: a cloud database left open on the Internet - bad security practice (control your access via 2fa or smt!)
- Result: attackers go after companies moving to the cloud, and an unprotected database is the easiest way in.

**My takeaway:** neither case needed a sophisticated attack, just bad practices. What I would fix:

- train staff so they can recognise an attack
- 2FA for anyone touching sensitive data
- keep logs and monitor them to catch unusual activity early
- store customer passwords salted and hashed with a strong algorithm
- keep cloud resources in a private network segment, not exposed to the Internet
- internal systems and personal data only reachable through a VPN

**Lab "What was taken?":** the module asks you to look up other real breaches and document them. → My answer, with three 2025 cases: [breach-analysis.md](breach-analysis.md)

## Types of Attackers

- Script kiddies: amateurs
- White hat: breaks in prior permission to look for vulnerabilities to improve the security of a network or system
- Grey hat: similar to white but biased can published vulnerabilities they found or report to the owner
- Black hat: takes advantage of vulnerability for gain
- Organized hackers (Anonymus): have cyber criminals, hacktivists(awareness about issues) terrorist and state sponsored hackers (pigs, commits sabotage on behalf of their government, well funded)

**Internal Threats**: Employees => clumsy
**External Threats**: Outsiders => have to gain access

**Stuxnet malware** was designed not just to hijack targeted computers but to actually cause physical damage to equipment controlled by computers
Non-Trivial distribution, Sophistication, Modular coding, Unique Target(patience), Motive.
**The Purpose of Cyberwarfare** gain advantage over adversaries via compromised info via espionage = disruption & chaos.

Module 1 Quiz Result: <img width="902" height="635" alt="image" src="https://github.com/user-attachments/assets/6a555e94-0d77-4399-8700-50ffbf9dfdc8" />

