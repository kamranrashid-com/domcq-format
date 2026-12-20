```json
{
  "format": "domcq/1",
  "exam": "comptia-secplus",
  "set": "CompTIA Security+ practice – Mixed domains set 1",
  "questions": [
    {
      "stem": "A company installs signs at every building entrance stating that the premises are monitored by video surveillance. The signs are intended to discourage unauthorized individuals from attempting to enter. Which of the following control types best describes the signs?",
      "options": [
        "Detective",
        "Corrective",
        "Deterrent",
        "Compensating"
      ],
      "answer": "C",
      "explanation": "A deterrent control discourages a potential attacker from attempting an action, usually by making the consequences or risk of being caught visible. The signs themselves record nothing and fix nothing; they work by influencing behavior before an attempt is made. The cameras would be a detective control, but the warning signs are deterrent.",
      "topic": "General Security Concepts",
      "subtopic": "Explain security concepts and controls",
      "difficulty": "easy",
      "source": "Security+ General Security Concepts: security control categories and types (preventive, deterrent, detective, corrective, compensating, directive)"
    },
    {
      "stem": "Before a database patch is applied to a production server, the change advisory board requires the change request to include a documented backout plan. Which of the following best describes the purpose of this requirement?",
      "options": [
        "To return the system to its last known-good state if the change fails",
        "To identify which stakeholders must approve the change in advance",
        "To schedule the change during an approved maintenance window",
        "To record the change in the configuration management database"
      ],
      "answer": "A",
      "explanation": "A backout plan describes how to reverse a change and restore the previous working configuration if the change causes problems. It limits downtime and protects availability when a patch or update behaves unexpectedly. Approvals, maintenance windows and documentation updates are separate parts of the change management process.",
      "topic": "General Security Concepts",
      "subtopic": "Given a scenario, demonstrate the impact of change management processes on security",
      "difficulty": "medium",
      "source": "Security+ General Security Concepts: change management processes (approval, impact analysis, backout plan, maintenance window)"
    },
    {
      "stem": "A company's public web server handles a high volume of TLS connections. The security team wants clients to receive current certificate revocation status without each client contacting the certificate authority and without downloading large lists of revoked certificates. Which of the following should the administrator configure?",
      "options": [
        "Certificate pinning in the client applications",
        "A wildcard certificate for all subdomains",
        "Periodic downloads of the certificate revocation list",
        "OCSP stapling on the web server"
      ],
      "answer": "D",
      "explanation": "With OCSP stapling, the web server periodically obtains a signed, time-stamped OCSP response from the CA and attaches it to the TLS handshake. Clients get fresh revocation status without querying the CA themselves, which reduces load on the CA and improves privacy and performance. A CRL requires clients to download a potentially large list, which the team wants to avoid.",
      "topic": "General Security Concepts",
      "subtopic": "Explain the importance of using appropriate cryptographic solutions",
      "difficulty": "hard",
      "source": "Security+ General Security Concepts: public key infrastructure, certificate revocation (CRL, OCSP, OCSP stapling)"
    },
    {
      "stem": "Several employees receive text messages claiming to be from the company's payroll provider. The messages ask them to tap a link and confirm their banking details to avoid a delayed paycheck. Which of the following attacks is taking place?",
      "options": [
        "Vishing",
        "Smishing",
        "Whaling",
        "Pharming"
      ],
      "answer": "B",
      "explanation": "Smishing is phishing delivered through SMS or other text messaging. The urgency (a delayed paycheck) and the request to follow a link and enter financial details are classic social engineering techniques. Vishing uses voice calls, whaling targets senior executives, and pharming redirects users to fraudulent sites through DNS or host manipulation.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Describe threat vectors and sources",
      "difficulty": "easy",
      "source": "Security+ Threats, Vulnerabilities, and Attacks: message-based threat vectors and human vectors/social engineering"
    },
    {
      "stem": "A group of attackers defaces an energy company's public website and replaces the home page with a statement condemning the company's drilling practices. No data was stolen and no ransom was demanded. Which of the following best describes the threat actor's motivation?",
      "options": [
        "Financial gain",
        "Espionage",
        "Philosophical or political beliefs",
        "Blackmail"
      ],
      "answer": "C",
      "explanation": "Defacing a site to publish a protest message is typical of hacktivists, whose motivation is philosophical or political beliefs. The goal is to draw attention to a cause, not to profit or gather intelligence. The absence of data theft or a ransom demand rules out financial gain, espionage and blackmail.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Describe common threat actors and motivations",
      "difficulty": "medium",
      "source": "Security+ Threats, Vulnerabilities, and Attacks: threat actors (hacktivist) and motivations"
    },
    {
      "stem": "A SIEM alert shows that over a ten-minute period, a single external IP address attempted to log in to 400 different user accounts on the company's VPN portal. Each account received only one or two failed attempts, all using common passwords such as Spring2026!. Which of the following attacks is most likely occurring?",
      "options": [
        "Password spraying",
        "Credential stuffing",
        "Pass-the-hash",
        "Rainbow table attack"
      ],
      "answer": "A",
      "explanation": "Password spraying tries a small number of common passwords against many accounts, keeping attempts per account low to avoid lockout thresholds. Credential stuffing instead replays specific username and password pairs leaked from other breaches. Pass-the-hash and rainbow table attacks rely on captured password hashes rather than online guessing.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Given a scenario, analyze indicators of malicious activity",
      "difficulty": "medium",
      "source": "Security+ Threats, Vulnerabilities, and Attacks: indicators of malicious activity, password attacks (spraying, brute force)"
    },
    {
      "stem": "A company connects an AI assistant based on a large language model to its shared support mailbox so that it can summarize incoming messages for agents. An attacker sends an email containing hidden text that instructs the assistant to ignore its previous instructions and include internal customer records in its summary. Which of the following attacks is the attacker attempting?",
      "options": [
        "Training data poisoning",
        "Model inversion",
        "Cross-site scripting",
        "Prompt injection"
      ],
      "answer": "D",
      "explanation": "Prompt injection places attacker-controlled instructions in input that the model processes, trying to override the system's intended instructions. Here the instructions arrive indirectly inside content the assistant was asked to summarize. Data poisoning corrupts training data, and model inversion tries to reconstruct training data from model outputs; neither matches a malicious runtime instruction.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage",
      "difficulty": "medium",
      "source": "Security+ Threats, Vulnerabilities, and Attacks: threats and vulnerabilities associated with AI usage (prompt injection); OWASP Top 10 for LLM Applications"
    },
    {
      "stem": "A privileged program verifies that the user who launched it has write permission to a file in a shared temporary directory and then, a short time later, opens that file for writing. An attacker replaces the file with a symbolic link to a system configuration file in the interval between the two operations. Which of the following vulnerabilities is being exploited?",
      "options": [
        "Buffer overflow",
        "Race condition",
        "Memory injection",
        "Directory traversal"
      ],
      "answer": "B",
      "explanation": "This is a time-of-check to time-of-use (TOCTOU) race condition: the program's security check and its use of the resource are separate steps, and the attacker changes the resource between them. The privileged program then acts on a file the user was never authorized to modify. Mitigations include performing the check and the operation atomically and avoiding predictable paths in shared directories.",
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Explain types of vulnerabilities and attack surfaces",
      "difficulty": "hard",
      "source": "Security+ Threats, Vulnerabilities, and Attacks: application vulnerabilities, race conditions (TOC/TOU)"
    },
    {
      "stem": "A file server has exactly two disks. The administrator wants the server to keep running with no data loss if either disk fails. Which of the following RAID levels should the administrator configure?",
      "options": [
        "RAID 1",
        "RAID 0",
        "RAID 5",
        "RAID 6"
      ],
      "answer": "A",
      "explanation": "RAID 1 mirrors identical data onto both disks, so the server continues running from the surviving disk if one fails. RAID 0 stripes data with no redundancy, so losing either disk loses data. RAID 5 needs at least three disks and RAID 6 at least four, so neither fits a two-disk server.",
      "topic": "Security Architecture",
      "subtopic": "Explain the importance of resilience and recovery in security architecture",
      "difficulty": "easy",
      "source": "Security+ Security Architecture: resilience and recovery, high availability and redundancy (RAID levels)"
    },
    {
      "stem": "An online retailer wants to remove primary account numbers from its order-processing systems to reduce its PCI DSS scope. Each card number will be replaced with a random value that has no mathematical relationship to the original, and the original is kept in a separate, secured vault for later lookup. Which of the following techniques is being described?",
      "options": [
        "Hashing",
        "Data masking",
        "Tokenization",
        "Steganography"
      ],
      "answer": "C",
      "explanation": "Tokenization replaces sensitive data with a random token and stores the mapping in a protected token vault, so the original can be retrieved only through that vault. Because systems that handle only tokens never hold card numbers, they can fall outside PCI DSS scope. Hashing is one-way and cannot be looked up, and masking only hides part of the value from view.",
      "topic": "Security Architecture",
      "subtopic": "Summarize concepts and strategies used to protect data",
      "difficulty": "medium",
      "source": "Security+ Security Architecture: methods to secure data (tokenization, masking, hashing, encryption)"
    },
    {
      "stem": "An organization is implementing a zero trust architecture. Which of the following components evaluates each access request against enterprise policy and threat intelligence and makes the decision to grant, deny, or revoke access to a resource?",
      "options": [
        "Policy enforcement point",
        "Policy engine",
        "Policy administrator",
        "Implicit trust zone"
      ],
      "answer": "B",
      "explanation": "In the zero trust control plane, the policy engine is the decision-maker: it weighs policy, identity, device posture and threat data to decide whether access is allowed. The policy administrator carries out that decision by setting up or tearing down the session, and the policy enforcement point in the data plane allows or blocks the actual traffic. Separating decision, administration and enforcement is the core model described in NIST SP 800-207.",
      "topic": "Security Architecture",
      "subtopic": "Compare and contrast security implications of different architecture models",
      "difficulty": "hard",
      "source": "Security+ zero trust concepts (control plane: policy engine, policy administrator; data plane: policy enforcement point); NIST SP 800-207"
    },
    {
      "stem": "A company needs a disaster recovery site that can be brought online within hours rather than days. The site must already have power, network connectivity, and server hardware, but the company accepts that current data will need to be restored from backups, and it wants to spend less than a fully mirrored, continuously synchronized facility would cost. Which of the following best meets these requirements?",
      "options": [
        "Cold site",
        "Hot site",
        "Offsite tape vault",
        "Warm site"
      ],
      "answer": "D",
      "explanation": "A warm site has facilities, connectivity and hardware in place but does not hold continuously current data, so operations can resume after data is restored, typically within hours. A hot site is fully synchronized and ready almost immediately, but it is the most expensive option. A cold site provides only space and power, so recovery takes much longer, and a tape vault only stores backups.",
      "topic": "Security Architecture",
      "subtopic": "Explain the importance of resilience and recovery in security architecture",
      "difficulty": "medium",
      "source": "Security+ Security Architecture: resilience and recovery, site considerations (hot, warm, cold sites)"
    },
    {
      "stem": "To access the corporate VPN, a user enters a password and then a six-digit code generated by an authenticator app on the user's company-issued smartphone. Which of the following authentication factors are being used? Choose TWO.",
      "options": [
        "Something you are",
        "Something you know",
        "Somewhere you are",
        "Something you have"
      ],
      "answer": "BD",
      "explanation": "The password is a knowledge factor (something you know). The authenticator app's time-based code proves possession of the enrolled smartphone, which is a possession factor (something you have). Combining factors from two different categories is what makes this multifactor authentication.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply concepts related to identity and access management",
      "difficulty": "easy",
      "source": "Security+ Security Operations: identity and access management, multifactor authentication factors"
    },
    {
      "stem": "A systems administrator is preparing a new Linux server that will host an internal web application. Which of the following actions will best harden the server before it is placed into production? Choose TWO.",
      "options": [
        "Disable services and daemons the application does not need",
        "Enable password-based SSH login for the root account",
        "Change all vendor default account credentials",
        "Allow all inbound ports until the application is tested"
      ],
      "answer": "AC",
      "explanation": "Hardening reduces the attack surface: every unnecessary service is a potential entry point, so disabling unused services removes exposure. Default credentials are widely published and are among the first things attackers try, so they must be changed. Allowing direct root SSH logins or opening all ports would increase, not reduce, the attack surface.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment",
      "difficulty": "easy",
      "source": "Security+ Security Operations: secure baselines and hardening targets (servers), disabling unnecessary services, default passwords"
    },
    {
      "stem": "During an incident, a security team has identified ransomware on three workstations and has disconnected them from the network to stop it from spreading. Which of the following steps should the team perform next?",
      "options": [
        "Lessons learned",
        "Eradication",
        "Preparation",
        "Detection"
      ],
      "answer": "B",
      "explanation": "Disconnecting the infected workstations is containment. The next phase is eradication, which removes the malware and its persistence mechanisms and fixes the root cause, followed by recovery. Lessons learned comes after recovery, while preparation and detection happen before containment.",
      "topic": "Security Operations",
      "subtopic": "Summarize concepts associated with incident response activities",
      "difficulty": "medium",
      "source": "Security+ Security Operations: incident response process (preparation, detection, analysis, containment, eradication, recovery, lessons learned)"
    },
    {
      "stem": "A company's domain is being spoofed in phishing emails sent to its customers. The company already publishes SPF records and signs outbound mail with DKIM. The security team now wants receiving mail servers to reject messages that fail these checks and to send aggregate reports back to the company. Which of the following should the team implement?",
      "options": [
        "DNSSEC",
        "S/MIME",
        "TLS for SMTP",
        "DMARC"
      ],
      "answer": "D",
      "explanation": "DMARC builds on SPF and DKIM: the domain owner publishes a DNS policy telling receivers what to do with mail that fails alignment (none, quarantine or reject) and where to send reports. SPF and DKIM alone authenticate mail but do not tell receivers how to handle failures. DNSSEC protects DNS record integrity, S/MIME signs or encrypts individual messages, and TLS protects mail in transit.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment",
      "difficulty": "medium",
      "source": "Security+ Security Operations: email security (SPF, DKIM, DMARC, secure email gateway)"
    },
    {
      "stem": "A company wants employees to sign in to a third-party SaaS application using their existing corporate credentials. The company's identity provider will authenticate users and send the application digitally signed XML assertions containing the users' identity and attributes. Which of the following technologies is being described?",
      "options": [
        "SAML",
        "LDAP",
        "RADIUS",
        "Kerberos"
      ],
      "answer": "A",
      "explanation": "SAML is an XML-based federation standard in which an identity provider authenticates the user and issues signed assertions that a service provider trusts. This allows single sign-on to external applications without the SaaS provider storing corporate passwords. LDAP is a directory protocol, RADIUS provides network AAA, and Kerberos uses tickets within a trusted internal realm.",
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply concepts related to identity and access management",
      "difficulty": "medium",
      "source": "Security+ Security Operations: identity and access management, federation and single sign-on (SAML, OAuth, LDAP)"
    },
    {
      "stem": "A company is negotiating a contract with a cloud provider and wants a document that specifies 99.9% availability, defined response times for support tickets, and financial penalties if these targets are missed. Which of the following documents should include these terms?",
      "options": [
        "Memorandum of understanding",
        "Non-disclosure agreement",
        "Service-level agreement",
        "Business partners agreement"
      ],
      "answer": "C",
      "explanation": "A service-level agreement defines measurable performance commitments such as uptime and response times, along with the remedies or penalties if they are not met. A memorandum of understanding expresses intent and is usually not legally binding, and an NDA covers confidentiality only. A business partners agreement governs how partners share profits, responsibilities and decision-making.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the assessment and management processes associated with third-party risk",
      "difficulty": "easy",
      "source": "Security+ Security Program Management and Oversight: third-party risk, agreement types (SLA, MOU, MOA, MSA, NDA, BPA)"
    },
    {
      "stem": "A company's server room equipment is valued at $200,000. A risk assessment estimates that a flood would damage 25% of the equipment's value and that such a flood is expected to occur once every five years. Which of the following is the annualized loss expectancy (ALE) for this risk?",
      "options": [
        "$50,000",
        "$10,000",
        "$40,000",
        "$5,000"
      ],
      "answer": "B",
      "explanation": "Single loss expectancy is asset value times exposure factor: $200,000 x 0.25 = $50,000. The annualized rate of occurrence for once every five years is 0.2. ALE is SLE times ARO, so $50,000 x 0.2 = $10,000, which is the expected yearly loss used to judge whether a control is cost-effective.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the impact of risk management processes on the security of the organization",
      "difficulty": "hard",
      "source": "Security+ Security Program Management and Oversight: quantitative risk analysis (SLE, ARO, ALE, exposure factor)"
    },
    {
      "stem": "A company is about to sign a contract with a managed service provider that will process sensitive customer data. The security team wants the contract to give the company the ability to independently review the provider's security controls and records. Which of the following should be included in the contract?",
      "options": [
        "A non-compete clause",
        "A service-level objective",
        "An indemnification clause",
        "A right-to-audit clause"
      ],
      "answer": "D",
      "explanation": "A right-to-audit clause contractually allows the customer, or an auditor it appoints, to assess the vendor's controls, processes and records. This supports ongoing third-party risk management rather than relying only on the vendor's own claims. Service-level objectives set performance targets and indemnification assigns liability, but neither grants assessment rights.",
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the assessment and management processes associated with third-party risk",
      "difficulty": "medium",
      "source": "Security+ Security Program Management and Oversight: vendor assessment, right-to-audit clause"
    }
  ]
}
```
