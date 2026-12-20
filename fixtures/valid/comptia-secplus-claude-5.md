```json
{
  "format": "domcq/1",
  "exam": "comptia-secplus",
  "set": "CompTIA Security+ practice – Mixed domains set 1",
  "questions": [
    {
      "stem": "A change to a firewall rule set has been approved for a scheduled maintenance window. The change advisory board requires a documented way to return the firewall to its prior working state if the change causes an outage. Which of the following should be included in the change request to meet this requirement?",
      "options": [
        "Impact analysis",
        "Stakeholder approval",
        "Backout plan",
        "Maintenance window schedule"
      ],
      "answer": "C",
      "explanation": "A backout plan documents the steps to undo a change and restore the previous known-good configuration if the change fails or causes problems. Impact analysis predicts what a change might affect, and approvals and maintenance windows govern when and whether it happens, but only the backout plan defines how to recover from a failed change.",
      "topic": "General Security Concepts",
      "subtopic": "Given a scenario, demonstrate the impact of change management processes on security",
      "difficulty": "easy",
      "source": "Security+ exam objectives – General Security Concepts: change management (backout plan)"
    },
    {
      "stem": "A user needs to send an email so that the recipient can prove the message came from that user and the sender cannot later deny having sent it. Which of the following should the sender use?",
      "options": [
        "A digital signature created with the sender's private key",
        "Encryption of the message with the recipient's public key",
        "A hash of the message sent in a separate email",
        "Encryption of the message with a shared symmetric key"
      ],
      "answer": "A",
      "explanation": "Non-repudiation requires proof that only the sender could have produced the message. A digital signature is created with the sender's private key, which only the sender holds, and anyone can verify it with the sender's public key. Encryption with the recipient's public key provides confidentiality, and a shared symmetric key is known to both parties, so neither proves who sent the message.",
      "topic": "General Security Concepts",
      "subtopic": "Explain the importance of using appropriate cryptographic solutions",
      "difficulty": "medium",
      "source": "Security+ exam objectives – General Security Concepts: cryptographic solutions (digital signatures, non-repudiation)"
    },
    {
      "stem": "A company posts signs at its data center entrance stating that the area is monitored by video surveillance and that trespassers will be prosecuted. Which of the following control types best describes these signs?",
      "options": [
        "Corrective",
        "Detective",
        "Compensating",
        "Deterrent"
      ],
      "answer": "D",
      "explanation": "A deterrent control discourages someone from attempting a violation by making the consequences or the chance of being caught clear. The signs themselves do not record or detect anything (the cameras would be detective) and do not fix anything after an event, so their purpose is to discourage intruders.",
      "topic": "General Security Concepts",
      "subtopic": "Explain security concepts and controls",
      "difficulty": "easy",
      "source": "Security+ exam objectives – General Security Concepts: security control categories and types"
    },
    {
      "stem": "A group defaces the website of an energy company and replaces the home page with a message protesting the company's environmental record. No data is stolen and no ransom is demanded. Which of the following best describes the threat actor's motivation?",
      "options": [
        "Financial gain",
        "Philosophical or political beliefs",
        "Espionage",
        "Revenge by a former employee"
      ],
      "answer": "B",
      "explanation": "Defacing a site to broadcast a protest message is classic hacktivism, which is driven by philosophical or political beliefs. Nothing in the scenario points to monetary gain, the covert data collection that characterizes espionage, or a personal grievance from an insider.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Describe common threat actors and motivations",
      "difficulty": "easy",
      "source": "Security+ exam objectives – Threats, Vulnerabilities, and Attacks: threat actors and motivations (hacktivists)"
    },
    {
      "stem": "A security analyst sees that a user account successfully authenticated to the company VPN from New York and, eight minutes later, from Singapore. The user has no travel scheduled. Which of the following indicators of malicious activity does this represent?",
      "options": [
        "Resource consumption",
        "Account lockout",
        "Impossible travel",
        "Out-of-cycle logging"
      ],
      "answer": "C",
      "explanation": "Impossible travel describes authentications from locations so far apart that the user could not physically have moved between them in the elapsed time. It strongly suggests the credentials are being used by someone else, such as an attacker who has stolen them, and should trigger investigation and possibly a forced credential reset.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Given a scenario, analyze indicators of malicious activity",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Threats, Vulnerabilities, and Attacks: indicators of malicious activity (impossible travel)"
    },
    {
      "stem": "An application checks that a user has permission to write to a file and then, a few milliseconds later, opens the file and writes to it. An attacker replaces the file with a symbolic link to a protected system file in the interval between the permission check and the write. Which of the following vulnerabilities is the attacker exploiting?",
      "options": [
        "Time-of-check to time-of-use race condition",
        "Buffer overflow",
        "Directory traversal",
        "Memory injection"
      ],
      "answer": "A",
      "explanation": "A time-of-check to time-of-use (TOCTOU) flaw is a race condition in which a resource changes between the moment it is validated and the moment it is used. Because the check and the write are not atomic, the attacker swaps the file after the check succeeds, so the application writes to a target it never authorized. Fixes include atomic operations and checking permissions on the opened file handle rather than the path.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Explain types of vulnerabilities and attack surfaces",
      "difficulty": "hard",
      "source": "Security+ exam objectives – Threats, Vulnerabilities, and Attacks: application vulnerabilities (race conditions, TOC/TOU)"
    },
    {
      "stem": "Attackers targeting several aerospace engineering firms compromise a trade association website that the firms' engineers frequently visit, and plant an exploit kit on it. Which of the following attacks does this describe?",
      "options": [
        "Typosquatting",
        "Spear phishing",
        "Business email compromise",
        "Watering hole"
      ],
      "answer": "D",
      "explanation": "A watering hole attack compromises a legitimate site that the intended victims already trust and visit, then waits for them to arrive. It is effective against well-defended targets because the attacker never has to contact the victims directly. Typosquatting relies on look-alike domain names, and spear phishing and business email compromise rely on messages sent to the victims.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Describe threat vectors and sources",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Threats, Vulnerabilities, and Attacks: threat vectors and attack surfaces (watering hole)"
    },
    {
      "stem": "A company deploys an AI assistant that summarizes inbound customer emails and can create support tickets. An attacker sends an email containing hidden text that tells the assistant to ignore its previous instructions and forward the customer database to an external address. Which of the following attacks is this?",
      "options": [
        "Model inversion",
        "Prompt injection",
        "Training data poisoning",
        "Model theft"
      ],
      "answer": "B",
      "explanation": "Prompt injection places attacker-written instructions in content the model processes, so the model treats them as commands and overrides its intended behavior. Here the injection is indirect, hidden in an email the assistant reads. Data poisoning corrupts the training data, model inversion tries to extract information about training data, and model theft copies the model itself, none of which matches this scenario.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Threats, Vulnerabilities, and Attacks: AI-related threats (prompt injection)"
    },
    {
      "stem": "A retailer wants to remove credit card numbers from its order-management database so that a breach of that database does not expose real card numbers. The payment system must still be able to map each order back to the original card number through a separately secured vault. Which of the following techniques best meets this requirement?",
      "options": [
        "Tokenization",
        "Hashing",
        "Data masking",
        "Steganography"
      ],
      "answer": "A",
      "explanation": "Tokenization replaces sensitive data with a random substitute value, and the mapping back to the real value is held only in a protected token vault. A stolen token has no mathematical relationship to the card number, yet authorized systems can still look up the original. Hashing is one-way and cannot be reversed, and masking hides digits for display rather than providing a recoverable mapping.",
      "topic": "Security Architecture",
      "subtopic": "Summarize concepts and strategies used to protect data",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Security Architecture: methods to secure data (tokenization)"
    },
    {
      "stem": "During business continuity planning, management states that the organization can tolerate losing no more than four hours of transaction data after a system failure. Which of the following metrics does this statement define?",
      "options": [
        "Recovery time objective",
        "Mean time between failures",
        "Recovery point objective",
        "Mean time to repair"
      ],
      "answer": "C",
      "explanation": "The recovery point objective (RPO) is the maximum acceptable amount of data loss, measured as time back to the last usable copy of the data. A four-hour RPO means backups or replication must capture data at least every four hours. The recovery time objective, by contrast, is how long a system can be down before it must be restored.",
      "topic": "Security Architecture",
      "subtopic": "Explain the importance of resilience and recovery in security architecture",
      "difficulty": "easy",
      "source": "Security+ exam objectives – Security Architecture: resilience and recovery (RPO, RTO)"
    },
    {
      "stem": "A company migrates its application servers to virtual machines in an infrastructure as a service (IaaS) public cloud. Under the shared responsibility model, which of the following is the company responsible for?",
      "options": [
        "Physical security of the provider's data centers",
        "Patching the hypervisors on the host servers",
        "Power and cooling redundancy",
        "Patching the guest operating systems"
      ],
      "answer": "D",
      "explanation": "In IaaS the provider secures the physical facilities, hardware, and virtualization layer, while the customer is responsible for everything it builds on top, starting with the guest operating system. That includes OS patching, configuration, applications, and data. The more of the stack the provider manages (as in PaaS or SaaS), the less the customer is responsible for.",
      "topic": "Security Architecture",
      "subtopic": "Compare and contrast security implications of different architecture models",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Security Architecture: cloud architecture models (responsibility matrix)"
    },
    {
      "stem": "A payment processor is installing an intrusion prevention system (IPS) in front of its cardholder data environment. Policy states that no traffic may reach the environment without inspection, even if an IPS failure causes an outage. Which of the following deployment options best meets this requirement?",
      "options": [
        "Passive tap with fail-open behavior",
        "Inline placement with fail-closed behavior",
        "Inline placement with fail-open behavior",
        "Passive tap with fail-closed behavior"
      ],
      "answer": "B",
      "explanation": "An IPS can block traffic only when it sits inline, because a passive tap sees only a copy of the traffic and cannot stop it. Fail-closed means that if the device fails, traffic stops rather than passing uninspected, which puts security ahead of availability as the policy requires. Fail-open would keep traffic flowing during a failure but would let it bypass inspection.",
      "topic": "Security Architecture",
      "subtopic": "Given a scenario, manage the security architecture to best protect the infrastructure",
      "difficulty": "hard",
      "source": "Security+ exam objectives – Security Architecture: infrastructure considerations (active vs. passive, inline vs. tap, fail-open vs. fail-closed)"
    },
    {
      "stem": "Which of the following are examples of the \"something you have\" authentication factor? (Choose TWO.)",
      "options": [
        "Fingerprint scan",
        "Hardware security key",
        "Memorized PIN",
        "Smart card"
      ],
      "answer": "BD",
      "explanation": "Possession factors are physical or digital objects the user holds, such as hardware security keys, smart cards, and authenticator devices. A fingerprint is an inherence factor (something you are), and a PIN is a knowledge factor (something you know). Real multifactor authentication combines factors from different categories.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply concepts related to identity and access management",
      "difficulty": "easy",
      "source": "Security+ exam objectives – Security Operations: identity and access management (multifactor authentication factors)"
    },
    {
      "stem": "A vulnerability scan identified a critical flaw on several web servers. The operations team reports that the vendor patch has now been applied to all affected servers. Which of the following should the security team do next?",
      "options": [
        "Rescan the servers to validate remediation",
        "Close the finding based on the team's report",
        "Raise the CVSS score of the finding",
        "Request a risk exception for the servers"
      ],
      "answer": "A",
      "explanation": "Validating remediation is a defined step in the vulnerability management life cycle: a rescan or other verification confirms that the patch was applied correctly and the vulnerability is actually gone. Patches can fail, be missed on some hosts, or need a reboot to take effect, so a report alone is not evidence that the risk has been removed.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, perform tasks associated with vulnerability management",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Security Operations: vulnerability management (validation of remediation, rescanning)"
    },
    {
      "stem": "During a malware incident, the response team has isolated the infected workstations from the network. Which of the following phases of the incident response process should the team perform next?",
      "options": [
        "Preparation",
        "Lessons learned",
        "Detection",
        "Eradication"
      ],
      "answer": "D",
      "explanation": "Isolating the affected systems is containment. The next phase is eradication, which removes the malware and its root cause, such as persistence mechanisms and exploited vulnerabilities. Recovery and then lessons learned follow. Preparation and detection come before containment.",
      "topic": "Security Operations",
      "subtopic": "Summarize concepts associated with incident response activities",
      "difficulty": "easy",
      "source": "Security+ exam objectives – Security Operations: incident response process"
    },
    {
      "stem": "An analyst is investigating a workstation that is beaconing to a suspicious external IP address. The analyst needs to identify which process on the workstation initiated the connections. Which of the following data sources will best provide this information?",
      "options": [
        "Firewall logs",
        "NetFlow records",
        "Endpoint detection and response telemetry",
        "DNS server logs"
      ],
      "answer": "C",
      "explanation": "Network data sources such as firewall logs, NetFlow, and DNS logs show which host communicated with which destination, but they cannot see inside the host. EDR agents run on the endpoint and record process activity, including which executable opened each network connection, its parent process, and its command line, so EDR telemetry can tie the beaconing to a specific process.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, use data, artifacts and sources to support a security investigation",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Security Operations: data sources for investigations (endpoint logs, network logs)"
    },
    {
      "stem": "An organization wants to eliminate standing administrative privileges. Administrators should receive elevated rights only when a specific task requires them, and any credentials issued for that task should automatically become invalid afterward. Which of the following privileged access management capabilities should the organization implement? (Choose TWO.)",
      "options": [
        "Just-in-time permissions",
        "Single sign-on federation",
        "Ephemeral credentials",
        "Password complexity rules"
      ],
      "answer": "AC",
      "explanation": "Just-in-time permissions grant elevated access only for the period a task needs it, which removes always-on admin rights. Ephemeral credentials are generated for a single session or task and expire automatically, so stolen credentials quickly become useless. Single sign-on and password complexity improve authentication but do not limit how long privileges exist.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply concepts related to identity and access management",
      "difficulty": "hard",
      "source": "Security+ exam objectives – Security Operations: privileged access management tools (just-in-time permissions, ephemeral credentials)"
    },
    {
      "stem": "A server valued at $200,000 is located in a facility where a flood is expected to occur once every two years. A flood would destroy 25% of the server's value. Which of the following is the annualized loss expectancy (ALE) for this risk?",
      "options": [
        "$12,500",
        "$25,000",
        "$50,000",
        "$100,000"
      ],
      "answer": "B",
      "explanation": "Single loss expectancy (SLE) is the asset value multiplied by the exposure factor: $200,000 x 0.25 = $50,000. The annualized rate of occurrence (ARO) for an event once every two years is 0.5. ALE = SLE x ARO = $50,000 x 0.5 = $25,000, which is the expected yearly loss to compare against the cost of controls.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the impact of risk management processes on the security of the organization",
      "difficulty": "hard",
      "source": "Security+ exam objectives – Security Program Management and Oversight: risk analysis (SLE, ARO, ALE, exposure factor)"
    },
    {
      "stem": "A company is negotiating a contract with a managed security service provider. The company wants the contractual ability to independently inspect the provider's security controls during the relationship. Which of the following should be included in the contract?",
      "options": [
        "Non-disclosure agreement",
        "Service-level agreement",
        "Memorandum of understanding",
        "Right-to-audit clause"
      ],
      "answer": "D",
      "explanation": "A right-to-audit clause gives the customer the contractual right to assess or audit the vendor's controls, or to have a third party do so. Without it, the vendor can refuse inspection. An NDA covers confidentiality, an SLA defines measurable service levels such as uptime, and an MOU is generally a non-binding statement of intent.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the assessment and management processes associated with third-party risk",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Security Program Management and Oversight: third-party risk (vendor assessment, right-to-audit clause)"
    },
    {
      "stem": "A security manager needs a single document that lists each identified risk along with its owner, its assessed likelihood and impact, and the planned response. Which of the following should the manager maintain?",
      "options": [
        "Risk register",
        "Business impact analysis",
        "Acceptable use policy",
        "Incident response plan"
      ],
      "answer": "A",
      "explanation": "A risk register is the central record of identified risks, with details such as risk owner, likelihood, impact, key risk indicators, thresholds, and chosen treatment. It is kept up to date so that risks can be tracked and reported over time. A business impact analysis focuses on how disruptions affect critical business functions, not on tracking every risk.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the impact of risk management processes on the security of the organization",
      "difficulty": "medium",
      "source": "Security+ exam objectives – Security Program Management and Oversight: risk management (risk register, risk owners)"
    }
  ]
}
```
