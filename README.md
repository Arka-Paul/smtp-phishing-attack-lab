# SMTP Phishing Attack Simulation

![Cybersecurity](https://img.shields.io/badge/Field-Cybersecurity-blue)
![Topic](https://img.shields.io/badge/Focus-Social%20Engineering-red)
![Technique](https://img.shields.io/badge/Technique-SMTP%20Enumeration-orange)

---

## Overview

This project demonstrates how multiple small security weaknesses can be combined to perform a targeted phishing attack inside an internal network.

The scenario begins with simple reconnaissance through shoulder-surfing, where visible information from an employee workstation reveals clues about internal communication patterns. Using this information, the organisation’s mail infrastructure is investigated through direct interaction with the SMTP service.

The assessment shows how SMTP misconfiguration, combined with contextual information gathered from observation, can allow an attacker to enumerate users, spoof internal sender identities, deliver a convincing phishing email, and ultimately trigger an outbound connection to an attacker-controlled listener.

---

## Attack Scenario

The exercise simulates a realistic attack progression within an internal network environment.

Initial reconnaissance reveals that the organisation uses an internal mail domain (`mail.vlab`) and Outlook as the primary email client. By connecting directly to the SMTP server and interacting with it using command-line tools, it becomes possible to enumerate valid users and test whether the server enforces sender authentication.

After identifying valid internal accounts, a phishing email is crafted that impersonates an internal security team member. The message closely mirrors the structure and tone of legitimate internal communications in order to increase credibility.

The attack demonstrates how weak SMTP controls can allow a spoofed email to be delivered to an internal user, potentially leading to command execution and remote interaction with the target system.

---

## Techniques Demonstrated

This project demonstrates several offensive security techniques:

* SMTP banner enumeration
* SMTP capability discovery using EHLO
* Username enumeration using the VRFY command
* Sender identity spoofing
* Phishing email crafting
* Reverse shell interaction
* Internal network reconnaissance

---

## Attack Workflow

The following stages were used to complete the assessment:

1. **Reconnaissance**
   Observation of a workstation revealed internal email structure and communication patterns.

2. **SMTP Banner Enumeration**
   Connection to port 25 revealed the mail server hostname and software banner.

3. **Feature Enumeration**
   The EHLO command was used to discover available SMTP features including VRFY.

4. **Username Enumeration**
   The VRFY command was used to identify valid internal accounts on the mail server.

5. **Sender Identity Identification**
   Based on contextual clues, the address `it-security@mail.vlab` was determined to be the most credible sender identity.

6. **SMTP Spoofing Test**
   The server accepted arbitrary sender addresses without authentication.

7. **Phishing Email Creation**
   A message was crafted to resemble legitimate internal communication regarding a security issue.

8. **Email Delivery via Netcat**
   The phishing message was delivered manually using SMTP commands.

9. **Listener Setup**
   A Netcat listener was created to demonstrate how an outbound connection could be received.

10. **Connection Verification**
    The listener successfully received a connection from the internal workstation, demonstrating how the attack chain could lead to remote interaction. 

---

## Tools Used

* Kali Linux
* Netcat (nc)
* SMTP protocol commands
* Bash shell
* Network enumeration techniques

---

## Key Security Findings

The exercise highlights several security weaknesses that increase the risk of phishing attacks:

* SMTP server allowed username enumeration using the VRFY command
* Sender addresses could be spoofed without authentication
* Internal users could receive messages from impersonated internal accounts
* Workstations were capable of initiating outbound connections
* Physical observation leaked valuable contextual information

These weaknesses significantly increase the effectiveness of targeted phishing campaigns.

---

## Repository Structure

```
smtp-phishing-attack-lab/
│
├── docs/
│   ├── phishing-lab-specification.pdf
│   └── phishing-attack-report.pdf
│
├── .gitignore
├── LICENSE
├── README.md
```

---

## Security Note

The techniques demonstrated in this project are provided for security research, awareness, and defensive training purposes. Understanding how phishing attacks are constructed helps organisations improve detection, configuration management, and user awareness programs.

---

## Author

Arka Paul
Cyber Security
