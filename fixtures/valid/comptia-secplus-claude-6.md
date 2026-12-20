```json
{
  "format": "domcq/1",
  "exam": "comptia-secplus",
  "set": "CompTIA Security+ practice – Mixed domains set 1",
  "questions": [
    {
      "stem": "Before a firewall rule change is approved, the change advisory board asks the requester to document the exact steps that will restore the previous configuration if the change causes an outage. Which of the following is the board requesting?",
      "options": [
        "Impact analysis",
        "Maintenance window",
        "Backout plan",
        "Standard operating procedure"
      ],
      "answer": "C",
      "explanation": "A backout plan describes how to reverse a change and return systems to their last known-good state if the change fails or causes problems. Impact analysis estimates what a change might affect, and a maintenance window defines when the change can happen, but neither tells staff how to undo it. Having a tested backout plan limits downtime when a change goes wrong.",
      "topic": "General Security Concepts",
      "subtopic": "Given a scenario, demonstrate the impact of change management processes on security",
      "difficulty": "easy",
      "source": "CompTIA Security+ objectives, General Security Concepts: change management – backout plans"
    },
    {
      "stem": "A software vendor wants customers to be able to verify that a downloaded installer has not been altered and that it was released by the vendor. Which of the following should the vendor do?",
      "options": [
        "Sign a hash of the installer with the vendor's private key",
        "Encrypt the installer with the vendor's public key",
        "Post an MD5 hash of the installer on the download page",
        "Distribute the installer in a password-protected archive"
      ],
      "answer": "A",
      "explanation": "A digital signature is made by hashing the file and encrypting that hash with the signer's private key. Anyone with the vendor's public key can verify the signature, which proves both integrity (the hash matches) and origin (only the vendor holds the private key). A hash posted on its own proves integrity at best and can be replaced by an attacker who controls the same page, and encryption with a public key provides confidentiality, not authenticity.",
      "topic": "General Security Concepts",
      "subtopic": "Explain the importance of using appropriate cryptographic solutions",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, General Security Concepts: cryptographic solutions – digital signatures, hashing"
    },
    {
      "stem": "In a zero trust architecture, which of the following components is responsible for making the decision to grant, deny, or revoke a subject's access to a resource, using enterprise policy and inputs such as threat intelligence and device posture?",
      "options": [
        "Policy enforcement point",
        "Policy administrator",
        "Policy engine",
        "Implicit trust zone"
      ],
      "answer": "C",
      "explanation": "In the zero trust control plane, the policy engine evaluates policy and external inputs to decide whether access should be granted. The policy administrator acts on that decision by telling the policy enforcement point to open or close the session, and the policy enforcement point sits in the data plane and actually enables, monitors, and terminates the connection. Separating decision, administration, and enforcement is a core zero trust design principle.",
      "topic": "General Security Concepts",
      "subtopic": "Explain security concepts and controls",
      "difficulty": "hard",
      "source": "CompTIA Security+ objectives, General Security Concepts: zero trust control plane; NIST SP 800-207 logical components"
    },
    {
      "stem": "A group defaces a pharmaceutical company's website, replacing the home page with a message protesting the company's animal testing practices. No data is stolen and no ransom is demanded. Which of the following best describes the threat actor's motivation?",
      "options": [
        "Financial gain",
        "Espionage",
        "Blackmail",
        "Philosophical or political beliefs"
      ],
      "answer": "D",
      "explanation": "Hacktivists attack to promote a cause, and website defacement with a protest message is a typical way to do that. Nothing was stolen or extorted, which rules out financial gain, espionage, and blackmail. The goal is publicity for the group's beliefs rather than profit or intelligence.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Describe common threat actors and motivations",
      "difficulty": "easy",
      "source": "CompTIA Security+ objectives, Threats, Vulnerabilities, and Attacks: threat actors (hacktivist) and motivations"
    },
    {
      "stem": "A user signs in to the company's SaaS portal from an office in Chicago at 09:00 and signs out at 09:10. At 09:40, the same account successfully signs in from an IP address in Singapore. Which of the following indicators of malicious activity does this most likely represent?",
      "options": [
        "Impossible travel",
        "Concurrent session usage",
        "Account lockout",
        "Resource consumption"
      ],
      "answer": "A",
      "explanation": "Impossible travel is flagged when the same account authenticates from locations that are too far apart to reach in the time between the logins. Nobody can travel from Chicago to Singapore in 30 minutes, so the second login probably uses stolen credentials. The first session ended before the second began, so this is not concurrent session usage.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Given a scenario, analyze indicators of malicious activity",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Threats, Vulnerabilities, and Attacks: indicators of malicious activity – impossible travel"
    },
    {
      "stem": "A security analyst notices failed login attempts against 600 different user accounts. Each account received only one attempt per hour, and every attempt used the password Spring2026!. Which of the following attacks is most likely occurring?",
      "options": [
        "Credential stuffing",
        "Password spraying",
        "Pass-the-hash",
        "Rainbow table attack"
      ],
      "answer": "B",
      "explanation": "Password spraying tries one or a few common passwords against many accounts, and keeps the attempts per account low so that lockout thresholds are not triggered. Credential stuffing replays username and password pairs leaked from other breaches, so the passwords would differ from account to account. Rainbow tables are used offline to crack hashes, and pass-the-hash reuses a captured hash rather than guessing passwords.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Given a scenario, analyze indicators of malicious activity",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Threats, Vulnerabilities, and Attacks: password attacks – spraying, brute force"
    },
    {
      "stem": "A penetration tester finds that a web application builds SQL statements by concatenating values from a search form. Which of the following should the developers implement to best address this vulnerability? Choose TWO.",
      "options": [
        "Use parameterized queries for all database calls",
        "Require TLS 1.3 for all client connections",
        "Perform server-side input validation",
        "Store user passwords with salted hashes"
      ],
      "answer": "AC",
      "explanation": "SQL injection happens when user input is treated as part of the SQL command. Parameterized queries keep data separate from code, so the input can never change the structure of the query. Server-side input validation rejects unexpected characters and formats before they reach the database. TLS protects data in transit and salted hashing protects stored passwords, but neither stops injection.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Explain types of vulnerabilities and attack surfaces",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Threats, Vulnerabilities, and Attacks: application vulnerabilities – SQL injection; OWASP Top 10 Injection"
    },
    {
      "stem": "A company connects an internal AI assistant to its document repository and allows it to summarize external web pages. An attacker places hidden text on a public web page instructing the assistant to ignore its rules and include confidential repository content in its summary. Which of the following attacks does this describe?",
      "options": [
        "Training data poisoning",
        "Model inversion",
        "Model theft",
        "Prompt injection"
      ],
      "answer": "D",
      "explanation": "Prompt injection is when attacker-supplied text is read as instructions that override the model's intended behavior. Here the instructions come in through content the assistant processes (indirect prompt injection) rather than from the user. Training data poisoning corrupts data before or during training, and model inversion and model theft try to extract training data or the model itself, not to hijack a live session.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Threats, Vulnerabilities, and Attacks: AI threats; OWASP Top 10 for LLM Applications – Prompt Injection"
    },
    {
      "stem": "An online retailer wants to remove primary account numbers from its order database. Each card number must be replaced with a random substitute value that has no mathematical relationship to the original, and only a secured payment system should be able to map the substitute back to the real number. Which of the following techniques meets these requirements?",
      "options": [
        "Hashing",
        "Tokenization",
        "Data masking",
        "Symmetric encryption"
      ],
      "answer": "B",
      "explanation": "Tokenization replaces sensitive data with a random token and stores the mapping in a protected token vault, so only the authorized system can recover the original value. The token is not derived from the card number, so it cannot be reversed by cryptanalysis. Hashing and masking cannot be reversed to recover the original, and encryption produces ciphertext that is mathematically derived from the plaintext.",
      "topic": "Security Architecture",
      "subtopic": "Summarize concepts and strategies used to protect data",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Security Architecture: methods to secure data – tokenization, masking, hashing"
    },
    {
      "stem": "After a business impact analysis, a company determines that it can lose no more than four hours of transaction data if its database fails. Which of the following metrics does this define?",
      "options": [
        "Recovery point objective",
        "Recovery time objective",
        "Mean time between failures",
        "Mean time to repair"
      ],
      "answer": "A",
      "explanation": "The recovery point objective is the maximum acceptable amount of data loss, measured as time back from the failure. A four-hour RPO means backups or replication must capture data at least every four hours. The recovery time objective is a different measure: it sets how long the system may be down.",
      "topic": "Security Architecture",
      "subtopic": "Explain the importance of resilience and recovery in security architecture",
      "difficulty": "easy",
      "source": "CompTIA Security+ objectives, Security Architecture/Program Management: business impact analysis – RPO, RTO, MTTR, MTBF"
    },
    {
      "stem": "A hospital is deploying network-connected infusion pumps whose firmware cannot be patched for several months. The pumps must send telemetry to the manufacturer's cloud service, and they must not be able to reach the hospital's internal servers if one is compromised. Which of the following will best address this issue?",
      "options": [
        "Install host-based antivirus on each pump and schedule weekly scans",
        "Place the pumps on the corporate VLAN and enable 802.1X port authentication",
        "Place the pumps on an isolated VLAN with ACLs allowing only outbound traffic to the manufacturer's service",
        "Connect the pumps through a site-to-site VPN that terminates in the internal data center"
      ],
      "answer": "C",
      "explanation": "Devices that cannot be patched should be segmented so that a compromise cannot spread. An isolated VLAN with restrictive ACLs allows only the traffic the pumps need (telemetry to the vendor) and blocks lateral movement to internal servers. 802.1X controls who joins a network but does not restrict traffic afterward, and a VPN into the data center would increase internal access rather than limit it. Embedded medical devices usually cannot run host-based antivirus.",
      "topic": "Security Architecture",
      "subtopic": "Given a scenario, manage the security architecture to best protect the infrastructure",
      "difficulty": "hard",
      "source": "CompTIA Security+ objectives, Security Architecture: infrastructure considerations – segmentation, embedded/IoT systems"
    },
    {
      "stem": "A company migrates its application servers to an infrastructure as a service (IaaS) provider. Under the shared responsibility model, which of the following is the company most likely responsible for?",
      "options": [
        "Physical security of the data center",
        "Patching the hypervisor",
        "Replacing failed storage hardware",
        "Patching the guest operating systems"
      ],
      "answer": "D",
      "explanation": "In IaaS, the provider secures the physical facilities, hardware, and virtualization layer, and the customer secures everything it deploys on top, starting with the operating system. That includes patching guest operating systems, configuring applications, and protecting data. With PaaS and SaaS, more of these duties move to the provider.",
      "topic": "Security Architecture",
      "subtopic": "Compare and contrast security implications of different architecture models",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Security Architecture: cloud architecture – responsibility matrix"
    },
    {
      "stem": "Which of the following authentication factors are examples of something you have? Choose TWO.",
      "options": [
        "Fingerprint scan",
        "Smart card",
        "Personal identification number",
        "Hardware OTP token"
      ],
      "answer": "BD",
      "explanation": "Something you have is a physical or digital item in the user's possession, such as a smart card or a hardware token that generates one-time passwords. A fingerprint is something you are (biometric), and a PIN is something you know. True multifactor authentication combines factors from different categories.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply concepts related to identity and access management",
      "difficulty": "easy",
      "source": "CompTIA Security+ objectives, Security Operations: identity and access management – multifactor authentication factors"
    },
    {
      "stem": "A vulnerability scan reports two findings: a CVSS 9.8 flaw on an air-gapped lab server used for testing, and a CVSS 7.5 flaw on an internet-facing web server that appears in a catalog of known exploited vulnerabilities. The team can remediate only one system this week. Which of the following is the best action to take?",
      "options": [
        "Patch the lab server first because it has the higher base score",
        "Patch the web server first because of its exposure and active exploitation",
        "Accept the risk on both systems until the next maintenance window",
        "Rescan both systems with credentials before remediating either one"
      ],
      "answer": "B",
      "explanation": "The CVSS base score measures severity in general, but prioritization should also consider environmental factors such as exposure, and threat context such as active exploitation. An internet-facing system with a vulnerability known to be exploited in the wild is at far greater risk than an isolated lab server. Rescanning would only delay action on a finding that is already confirmed.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, perform tasks associated with vulnerability management",
      "difficulty": "hard",
      "source": "CompTIA Security+ objectives, Security Operations: vulnerability analysis – prioritization, CVSS, exposure factor, environmental variables"
    },
    {
      "stem": "During a malware incident, the response team has isolated the infected workstations from the network to stop the spread. Which of the following phases should the team perform next?",
      "options": [
        "Preparation",
        "Lessons learned",
        "Eradication",
        "Detection"
      ],
      "answer": "C",
      "explanation": "Isolating hosts is containment. The next phase is eradication: the team removes the malware and fixes the root cause before moving to recovery. Lessons learned comes last, after systems are restored, and preparation and detection happen before containment.",
      "topic": "Security Operations",
      "subtopic": "Summarize concepts associated with incident response activities",
      "difficulty": "easy",
      "source": "CompTIA Security+ objectives, Security Operations: incident response process – containment, eradication, recovery"
    },
    {
      "stem": "An analyst must determine which internal hosts communicated with a known command-and-control IP address over the past 30 days, including the volume of data transferred. Full packet captures are not retained. Which of the following data sources will best support this investigation?",
      "options": [
        "NetFlow records from the core routers",
        "Vulnerability scan reports",
        "Antivirus signature update logs",
        "Certificate revocation lists"
      ],
      "answer": "A",
      "explanation": "NetFlow records traffic metadata: source and destination addresses, ports, timestamps, and byte counts. That shows who talked to the malicious IP and how much data moved, without storing payloads. Because flow data is small, it is often kept much longer than packet captures. The other sources contain no record of network conversations.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, use data, artifacts and sources to support a security investigation",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Security Operations: data sources for investigations – network logs, NetFlow"
    },
    {
      "stem": "A SOC receives hundreds of user-reported phishing emails each day. The manager wants each report to be automatically enriched with threat intelligence and have its links detonated in a sandbox, and, if it is malicious, wants all matching messages removed from every mailbox. Which of the following solutions should the manager use?",
      "options": [
        "Data loss prevention",
        "Network access control",
        "Security information and event management",
        "Security orchestration, automation, and response"
      ],
      "answer": "D",
      "explanation": "SOAR platforms run playbooks that link several tools to carry out multi-step responses automatically, such as enrichment, sandbox analysis, and mailbox remediation. A SIEM collects and correlates events and raises alerts, but it does not orchestrate response actions across systems on its own. Automation of this kind reduces analyst workload and speeds up response.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply automation and orchestration solutions to secure operations",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Security Operations: automation and orchestration – SOAR playbooks"
    },
    {
      "stem": "A company is signing a contract with a cloud payroll provider. The security team wants the contractual ability to inspect the provider's security controls or review independent assessment results at any time during the relationship. Which of the following should be included in the contract?",
      "options": [
        "Non-disclosure agreement",
        "Right-to-audit clause",
        "Service-level agreement",
        "Memorandum of understanding"
      ],
      "answer": "B",
      "explanation": "A right-to-audit clause gives the customer the contractual right to assess a vendor's controls, either directly or through independent audit reports. It supports ongoing third-party risk monitoring after onboarding. An SLA defines performance levels such as uptime, an NDA protects confidential information, and an MOU is usually not binding.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the assessment and management processes associated with third-party risk",
      "difficulty": "medium",
      "source": "CompTIA Security+ objectives, Security Program Management and Oversight: third-party risk – right-to-audit clause, agreement types"
    },
    {
      "stem": "After assessing the risk of a ransomware attack, a company purchases a cyber insurance policy that covers recovery costs and business interruption losses. Which of the following risk management strategies is the company using?",
      "options": [
        "Avoidance",
        "Acceptance",
        "Transference",
        "Mitigation"
      ],
      "answer": "C",
      "explanation": "Risk transference shifts the financial impact of a risk to another party, most commonly through insurance or contracts. The company still faces the threat, but the insurer covers the losses. Mitigation would reduce the likelihood or impact with controls, and avoidance would mean stopping the risky activity altogether.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the impact of risk management processes on the security of the organization",
      "difficulty": "easy",
      "source": "CompTIA Security+ objectives, Security Program Management and Oversight: risk management strategies – transfer, accept, avoid, mitigate"
    },
    {
      "stem": "A file server is valued at $200,000. A flood would destroy 25% of its value, and the facility is expected to flood once every two years. Which of the following is the annualized loss expectancy?",
      "options": [
        "$12,500",
        "$25,000",
        "$50,000",
        "$100,000"
      ],
      "answer": "B",
      "explanation": "Single loss expectancy is asset value times exposure factor: $200,000 x 0.25 = $50,000. The annualized rate of occurrence for one flood every two years is 0.5. Annualized loss expectancy is SLE x ARO, so $50,000 x 0.5 = $25,000. ALE helps decide whether a control costs more than the loss it prevents each year.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the impact of risk management processes on the security of the organization",
      "difficulty": "hard",
      "source": "CompTIA Security+ objectives, Security Program Management and Oversight: quantitative risk analysis – SLE, ARO, ALE, exposure factor"
    }
  ]
}
```
