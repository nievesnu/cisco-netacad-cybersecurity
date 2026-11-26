## Module 4: Protecting the Organization

### Security Appliances

Security appliances can be standalone devices (e.g., routers) or software tools that run on a network device. They are generally categorized as follows:

#### Routers

Primarily used to connect network segments. They also offer basic traffic filtering, helping control communication between different segments.

#### Firewalls

Firewalls inspect network traffic for malicious behavior and apply security policies to allow or block traffic. Types include:

* **Network layer firewall**: Filters by IP addresses.
* **Transport layer firewall**: Filters by data ports and connection states.
* **Application layer firewall**: Filters by applications or services.
* **Context-aware layer firewall**: Filters by user, device, role, and threat profile.
* **Proxy server**: Filters web content requests.
* **Reverse proxy server**: Protects and manages access to web servers.
* **NAT firewall**: Hides internal IP addresses.
* **Host-based firewall**: Filters traffic on individual systems.

#### Intrusion Prevention Systems (IPS)

Use traffic signatures to detect and block malicious activities in real-time.

#### Virtual Private Networks (VPNs)

Create secure encrypted tunnels for remote access and interconnect branch offices securely.

#### Antimalware/Antivirus

Identify and block malicious code using signature and behavior-based analysis.

#### Other Security Devices

Include web/email security appliances, decryption tools, access control servers, and management systems.

---

### Port Scanning

Each application uses a port number for communication. Port scanning probes for open ports, which can:

* Reveal running services and the OS (used in attacks)
* Help network admins verify firewall configurations

Example using Nmap:

```
Nmap my ip: https://hackertarget.com/nmap-online-port-scanner/
Starting Nmap 7.80 ( https://nmap.org ) at 2025-07-16 10:27 UTC
Nmap scan report for **.***.***.**.dyn.user.ono.com (**.***.***.**)
Host is up (0.12s latency).

PORT     STATE    SERVICE       VERSION
21/tcp   filtered ftp
22/tcp   filtered ssh
23/tcp   closed   telnet
80/tcp   filtered http
110/tcp  closed   pop3
143/tcp  closed   imap
443/tcp  filtered https
3389/tcp closed   ms-wbt-server

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 2.66 seconds
```

---

### IDS vs IPS

* **Intrusion Detection System (IDS)**: Monitors and alerts on suspicious traffic.
* **Intrusion Prevention System (IPS)**: Monitors and actively blocks malicious traffic.

Image: Cisco's Threat Grid <img width="1054" height="563" alt="image" src="https://github.com/user-attachments/assets/468dbc24-3cc8-48ce-80c0-0223c24ca88a" />

#### Teams Involved

* **SOC (Security Operations Center)**: watches everything and turns raw alerts into data you can act on.
* **Incident Response**: gets reliable forensic evidence and analyses what the attacker did, so the fix comes faster.
* **Threat Intelligence**: studies threats and feeds that back to improve the organisation's defences.
* **Engineering**: applies what the others find, as fast as possible and ideally automated.
---

### Security Best Practices

* **Risk assessment**: Identify valuable assets and risks.
* **Security policies**: Define rules, roles, and responsibilities.
* **Physical security**: Restrict access to equipment.
* **HR security**: Perform background checks.
* **Backups**: Regularly back up and test data recovery.
* **Patching**: Keep systems updated.
* **Access control**: Use role-based permissions and strong authentication.
* **Incident response**: Employ and drill response teams.
* **Monitoring tools**: Use integrated analytics tools.
* **Network security devices**: Use next-gen routers/firewalls.
* **Endpoint security**: Use enterprise antimalware.
* **User education**: Train staff on security.
* **Data encryption**: Encrypt all sensitive data.

---

### Behavior-Based Security

* **Honeypots**: Decoy systems that trap attackers and log their behavior.
* **Cisco Cyber Threat Defense**: Uses behavior-based detection to identify the who/what/when/where/how of attacks.
<img width="508" height="398" alt="image" src="https://github.com/user-attachments/assets/92049cfd-1073-4d02-8ed6-b9d7ac0a3da4" />

#### NetFlow Technology

Collects metadata about network traffic, showing who, when, and how devices access the network.
<img width="531" height="426" alt="image" src="https://github.com/user-attachments/assets/6e320fe0-7872-4e45-9083-ca28d6d58174" />

---

### Penetration Testing

A controlled attack to identify and fix vulnerabilities:

1. **Planning**: Information gathering and footprinting.
2. **Scanning**: Port/vulnerability scanning and enumeration.
3. **Gaining Access**: Exploiting systems via payloads, social engineering, or misconfigurations.
4. **Maintaining Access**: Staying undetected using backdoors, Trojans, and rootkits.
5. **Reporting**: Share findings to improve defenses.

---

### Impact Reduction

* **Communicate**: Internally and externally, be transparent.
* **Accountability**: Own up and respond sincerely.
* **Details**: Disclose what happened and what was compromised.
* **Cause**: Investigate and identify the breach vector.
* **Apply Lessons**: Improve systems based on findings.
* **Recheck**: Ensure no backdoors remain.
* **Educate**: Train staff and stakeholders.

---

### Risk Management

An ongoing process to find risks and reduce their impact. Risk never goes to zero: the point is to decide what level is acceptable by comparing the impact of a threat with what it costs to control it. Key rule: **a control should never cost more than the asset it protects.**

1. **Frame**: list the threats (attacks, service outages, reputation damage, legal liability, loss of intellectual property…).
2. **Assess**: how bad is each one? Some can stop the whole company, others are just annoying. It can be measured in money (quantitative) or by impact on operations (qualitative).
3. **Respond**: action plan, deciding for each risk whether to eliminate, mitigate, transfer (e.g. insurance) or accept it.
4. **Monitor**: keep reviewing, especially the risks that were accepted.

---

### Cisco CSIRT

Cisco’s Computer Security Incident Response Team works with global partners (FIRST, NSIE, DSIE, DNS-OARC) to stay updated on threats.

#### Security Tools & Practices:

* **Playbooks**: Provide case-based response guides.
* **Detection/Prevention**: Use tools like SIEM and DLP.
* **Cisco Identity Services Engine (ISE)/TrustSec**: Enforce role-based access to resources.

---


**Quick recap for myself:**

* **IDS**: compares traffic against rules/signatures and *alerts*.
* **IPS**: same, but *blocks* the traffic when a rule matches.
* **DLP**: stops sensitive data from leaving the network.
* **SIEM**: collects logs and alerts from all the security devices and analyses them, live and historically.

---
### Exam Result

<img width="917" height="619" alt="image" src="https://github.com/user-attachments/assets/8454898c-79ba-49d5-8796-b703fda84672" />

---
