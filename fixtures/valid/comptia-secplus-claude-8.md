```json
{
  "format": "domcq/1",
  "exam": "comptia-secplus",
  "set": "CompTIA Security+ practice – Mixed domains set 1",
  "questions": [
    {
      "stem": "A company posts signs at every building entrance stating that the premises are monitored by video surveillance. Which of the following control types do the signs best represent?",
      "options": [
        "Corrective",
        "Detective",
        "Deterrent",
        "Compensating"
      ],
      "answer": "C",
      "explanation": "A deterrent control discourages a potential attacker from trying to violate policy in the first place. The signs record nothing and stop nothing; they work by making an intruder expect to be seen and caught. The cameras themselves would be detective controls, but the signs are deterrents.",
      "rationales": {
        "A": "Corrective controls fix or limit damage after an incident, such as restoring from backup; a sign does not do this.",
        "B": "Detective controls identify and record events, which the cameras do, but the signs only warn.",
        "C": "Correct: the signs aim to discourage attempts by warning that activity is being watched.",
        "D": "Compensating controls replace a primary control that cannot be used; nothing here is being substituted."
      },
      "topic": "General Security Concepts",
      "subtopic": "Explain security concepts and controls",
      "difficulty": "easy",
      "source": "Security+ General Security Concepts – security control categories and types (deterrent, detective, corrective, compensating)"
    },
    {
      "stem": "Before a patch is applied to a production database server, the change advisory board requires the team to document the exact steps for returning the server to its previous state if the patch causes failures. Which of the following is the board requiring?",
      "options": [
        "Impact analysis",
        "Backout plan",
        "Maintenance window",
        "Standard operating procedure"
      ],
      "answer": "B",
      "explanation": "A backout plan is the documented procedure for reversing a change and restoring the system to its last known good state if the change fails. Change management requires it so that a failed change causes as short an outage as possible. It is separate from deciding whether the change is worth making or when it happens.",
      "rationales": {
        "A": "Impact analysis assesses what a change could affect and how risky it is; it does not give rollback steps.",
        "B": "Correct: a backout plan documents how to undo the change and restore the previous state.",
        "C": "A maintenance window is the scheduled time for the change, not the steps for reversing it.",
        "D": "An SOP describes how a routine task is normally done, not how to reverse one specific change."
      },
      "topic": "General Security Concepts",
      "subtopic": "Given a scenario, demonstrate the impact of change management processes on security",
      "difficulty": "medium",
      "source": "Security+ General Security Concepts – change management: business processes and technical implications (backout plan)"
    },
    {
      "stem": "A web server administrator wants browsers to receive certificate revocation status during the TLS handshake. Each client should not have to contact the certificate authority's responder, which adds latency and shows the CA which sites users visit. Which of the following should the administrator implement?",
      "options": [
        "Publishing a certificate revocation list",
        "Enabling certificate pinning",
        "Deploying a wildcard certificate",
        "Enabling OCSP stapling"
      ],
      "answer": "D",
      "explanation": "With OCSP stapling, the web server queries the CA's OCSP responder at intervals and attaches (staples) the signed, time-stamped response to the TLS handshake. Clients get fresh revocation status without contacting the CA themselves, which saves time and keeps their browsing private from the CA. The response is signed by the CA, so the server cannot forge it.",
      "rationales": {
        "A": "A CRL still has to be downloaded by each client, and these lists are often large and out of date.",
        "B": "Pinning ties a site to a known certificate or key; it does not provide revocation status.",
        "C": "A wildcard certificate covers many subdomains but has nothing to do with checking revocation.",
        "D": "Correct: the server staples a CA-signed OCSP response to the handshake, so clients need not query the CA."
      },
      "topic": "General Security Concepts",
      "subtopic": "Explain the importance of using appropriate cryptographic solutions",
      "difficulty": "hard",
      "source": "Security+ General Security Concepts – public key infrastructure: certificates, CRL, OCSP"
    },
    {
      "stem": "A group defaces a government agency's public website, replacing the home page with slogans protesting a new environmental policy. No ransom or payment is demanded. Which of the following best describes the threat actor?",
      "options": [
        "Hacktivist",
        "Nation-state actor",
        "Organized crime group",
        "Insider threat"
      ],
      "answer": "A",
      "explanation": "Hacktivists attack to promote a political, social or philosophical cause, and defacing websites with protest messages is a typical method. Here the attackers want public attention for their cause, not money and not covert espionage, and that motivation is what identifies a hacktivist.",
      "rationales": {
        "A": "Correct: a public protest message with no financial demand fits an actor driven by philosophical or political beliefs.",
        "B": "Nation-state actors usually aim for espionage or disruption and stay hidden rather than posting protest slogans.",
        "C": "Organized crime is driven by money, but no ransom or payment was demanded.",
        "D": "Nothing suggests the attackers are employees or others with authorized internal access."
      },
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Describe common threat actors and motivations",
      "difficulty": "easy",
      "source": "Security+ Threats, Vulnerabilities, and Attacks – threat actors (hacktivist) and motivations (philosophical/political beliefs)"
    },
    {
      "stem": "A SIEM alert shows that an employee's account authenticated to the company VPN from Chicago at 08:05 and then from Singapore at 08:25 on the same day. The employee works from the Chicago office. Which of the following indicators of malicious activity does this alert describe?",
      "options": [
        "Resource consumption",
        "Account lockout",
        "Impossible travel",
        "Blocked content"
      ],
      "answer": "C",
      "explanation": "Impossible travel means one account authenticating from places so far apart that no one could travel between them in the time between logins. Twenty minutes between Chicago and Singapore is physically impossible, which strongly suggests that someone else is using stolen credentials. SIEM and identity platforms commonly flag this automatically.",
      "rationales": {
        "A": "Resource consumption is unusual CPU, memory, bandwidth or storage use, not where logins come from.",
        "B": "Account lockout follows repeated failed logins, but both of these logins succeeded.",
        "C": "Correct: logins from two distant locations 20 minutes apart cannot both come from the legitimate user.",
        "D": "Blocked content means security tools stopping access to content, which is not happening here."
      },
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Given a scenario, analyze indicators of malicious activity",
      "difficulty": "medium",
      "source": "Security+ Threats, Vulnerabilities, and Attacks – indicators of malicious activity (impossible travel)"
    },
    {
      "stem": "While reviewing web server logs, an analyst sees repeated requests to the login page where the username field contains the value admin' OR '1'='1' -- followed by successful logins. Which of the following attacks is most likely occurring?",
      "options": [
        "Cross-site scripting",
        "SQL injection",
        "Directory traversal",
        "Buffer overflow"
      ],
      "answer": "B",
      "explanation": "The single quote closes the string in the application's SQL statement, OR '1'='1' makes the condition always true, and -- comments out the rest of the query, such as the password check. This is classic SQL injection, which works when user input is placed directly into a query. Parameterized queries and input validation prevent it.",
      "rationales": {
        "A": "XSS injects script into pages that other users' browsers run, usually with script tags, not SQL logic.",
        "B": "Correct: the input changes the SQL query's logic so the login check always succeeds.",
        "C": "Directory traversal uses sequences such as ../ to reach files outside the web root.",
        "D": "A buffer overflow sends more data than a memory buffer can hold, not crafted query syntax."
      },
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Given a scenario, analyze indicators of malicious activity",
      "difficulty": "medium",
      "source": "Security+ Threats, Vulnerabilities, and Attacks – application attacks and injection indicators (SQL injection)"
    },
    {
      "stem": "A company's AI assistant summarizes external web pages for employees. An attacker publishes a page with hidden text that tells the assistant to put the user's recent email subjects into a link pointing to an attacker-controlled site. The model's training data and weights have not been changed. Which of the following best describes this attack?",
      "options": [
        "Training data poisoning",
        "Model inversion",
        "AI hallucination",
        "Prompt injection"
      ],
      "answer": "D",
      "explanation": "Prompt injection is crafted input that causes a language model to ignore its intended instructions and follow the attacker's. When the malicious instructions sit in content the model processes, such as a web page, it is called indirect prompt injection. Because the training data and weights are untouched, this is an input attack, not a training-time attack.",
      "rationales": {
        "A": "Data poisoning corrupts the training data, and the stem says the training data and weights are unchanged.",
        "B": "Model inversion tries to reconstruct training data from a model's outputs; it does not hijack its instructions.",
        "C": "A hallucination is false output the model makes up by itself, not behavior directed by an attacker.",
        "D": "Correct: hidden instructions in content the model reads take over its behavior, which is (indirect) prompt injection."
      },
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Summarize threats and vulnerabilities associated with artificial intelligence (AI) usage",
      "difficulty": "hard",
      "source": "Security+ Threats, Vulnerabilities, and Attacks – threats and vulnerabilities associated with AI usage (prompt injection)"
    },
    {
      "stem": "Several employees receive text messages on their mobile phones that appear to come from the IT department. The messages say their passwords expire today and include a link to a password reset page. Which of the following best describes this threat vector?",
      "options": [
        "Smishing",
        "Vishing",
        "Whaling",
        "Typosquatting"
      ],
      "answer": "A",
      "explanation": "Smishing is phishing carried out over SMS text messages. The attacker uses an urgent, authoritative message to get victims to tap a link and enter their credentials. What makes it smishing rather than another kind of phishing is the delivery channel, SMS.",
      "rationales": {
        "A": "Correct: phishing delivered by SMS text message is smishing.",
        "B": "Vishing is phishing by voice call, but these were text messages.",
        "C": "Whaling targets senior executives, while this campaign went to ordinary employees.",
        "D": "Typosquatting registers misspelled domains to catch users who mistype a URL."
      },
      "topic": "Threats, Vulnerabilities, and Attacks",
      "subtopic": "Describe threat vectors and sources",
      "difficulty": "easy",
      "source": "Security+ Threats, Vulnerabilities, and Attacks – message-based threat vectors and human vectors/social engineering (SMS)"
    },
    {
      "stem": "A payment processor wants to replace the card numbers in its order database with random surrogate values that have no mathematical relationship to the originals. The real card numbers will be kept in a separate, secured vault so that they can be retrieved when refunds are issued. Which of the following data protection methods meets these requirements?",
      "options": [
        "Hashing",
        "Data masking",
        "Tokenization",
        "Steganography"
      ],
      "answer": "C",
      "explanation": "Tokenization replaces sensitive data with a random token and keeps the mapping to the real value in a protected token vault. The token cannot be reversed mathematically, so a stolen database is of little use, but authorized systems can still look up the original value. This is why it is widely used to reduce PCI DSS scope.",
      "rationales": {
        "A": "A hash is derived mathematically from the input and is one-way, so the card number could not be retrieved for refunds.",
        "B": "Masking hides part of the data, for example on screen, but does not swap in tokens that can be looked up in a vault.",
        "C": "Correct: random tokens replace the data, and a secure vault maps them back to the real values when needed.",
        "D": "Steganography hides data inside other files; it does not replace values with surrogates."
      },
      "topic": "Security Architecture",
      "subtopic": "Summarize concepts and strategies used to protect data",
      "difficulty": "medium",
      "source": "Security+ Security Architecture – methods to secure data (tokenization, masking, hashing)"
    },
    {
      "stem": "A financial services firm needs a recovery site that can take over critical operations within minutes of a disaster. The site must already have fully configured hardware and near-real-time data replication from the primary data center. Which of the following should the firm use?",
      "options": [
        "Cold site",
        "Hot site",
        "Warm site",
        "Offsite tape vault"
      ],
      "answer": "B",
      "explanation": "A hot site is a fully equipped, running duplicate of the production environment with current or near-current data, so operations can move there almost at once. It costs the most to maintain, but it is the only site type that meets a recovery time of minutes. Warm and cold sites trade slower recovery for lower cost.",
      "rationales": {
        "A": "A cold site has space and power but no ready systems, so recovery takes days or weeks.",
        "B": "Correct: a hot site has configured hardware and current data and can take over within minutes.",
        "C": "A warm site has some equipment, but systems and data need work before use, which takes hours or days.",
        "D": "A tape vault stores backups only and has no systems to run operations on."
      },
      "topic": "Security Architecture",
      "subtopic": "Explain the importance of resilience and recovery in security architecture",
      "difficulty": "medium",
      "source": "Security+ Security Architecture – resilience and recovery: site considerations (hot, warm, cold)"
    },
    {
      "stem": "In a zero trust architecture, which of the following components evaluates an access request against enterprise policy and other inputs, such as threat intelligence and device posture, and makes the final decision to grant, deny or revoke access to a resource?",
      "options": [
        "Policy engine",
        "Policy enforcement point",
        "Policy administrator",
        "Implicit trust zone"
      ],
      "answer": "A",
      "explanation": "In the zero trust control plane, the policy engine makes the trust decision by weighing policy and context about the subject, device and threats. The policy administrator then carries out that decision by opening or closing the communication path. The policy enforcement point, in the data plane, enables, monitors and terminates the actual connection.",
      "rationales": {
        "A": "Correct: the policy engine is the control plane component that makes the grant, deny or revoke decision.",
        "B": "The PEP sits in the data plane and enforces decisions on connections; it does not make them.",
        "C": "The policy administrator carries out the engine's decision by setting up or tearing down the session.",
        "D": "The implicit trust zone is the area behind the PEP, not a component that makes decisions."
      },
      "topic": "Security Architecture",
      "subtopic": "Compare and contrast security implications of different architecture models",
      "difficulty": "hard",
      "source": "Security+ zero trust concepts (control plane: policy engine, policy administrator; data plane: PEP); NIST SP 800-207"
    },
    {
      "stem": "A network administrator needs a security device that can detect malicious traffic and automatically block it in real time before it reaches the internal application servers. Which of the following solutions should the administrator use?",
      "options": [
        "An IDS connected to a SPAN port",
        "A jump server in the screened subnet",
        "A load balancer in front of the servers",
        "An IPS deployed inline"
      ],
      "answer": "D",
      "explanation": "An intrusion prevention system placed inline sits directly in the traffic path, so it can drop malicious packets before they reach their destination. An IDS on a SPAN port or tap gets only a copy of the traffic, so it can alert but cannot reliably stop an attack. How a device is attached determines whether it can block traffic.",
      "rationales": {
        "A": "An IDS on a SPAN port sees only copied traffic, so it can alert but not block attacks in line.",
        "B": "A jump server secures administrative access; it does not inspect and block traffic.",
        "C": "A load balancer spreads traffic across servers for availability; it is not an attack-blocking control.",
        "D": "Correct: an inline IPS is in the traffic path and can drop malicious packets in real time."
      },
      "topic": "Security Architecture",
      "subtopic": "Given a scenario, manage the security architecture to best protect the infrastructure",
      "difficulty": "medium",
      "source": "Security+ Security Architecture – infrastructure considerations: device placement, active vs passive, inline vs tap/monitor, IDS/IPS"
    },
    {
      "stem": "A company requires multifactor authentication for remote access. Which of the following login methods meet this requirement? (Choose TWO.)",
      "options": [
        "A password and an answer to a security question",
        "A smart card and the card's PIN",
        "A fingerprint scan and a facial recognition scan",
        "A password and a code from an authenticator app"
      ],
      "answer": "BD",
      "explanation": "MFA requires factors from at least two different categories: something you know, something you have and something you are. A smart card (have) with a PIN (know), and a password (know) with an authenticator app code (have), each combine two categories. Two items from the same category, such as two secrets or two biometrics, are still single-factor.",
      "rationales": {
        "A": "A password and a security answer are both something you know, so this is single-factor.",
        "B": "Correct: the smart card is something you have and the PIN is something you know.",
        "C": "A fingerprint and a face scan are both something you are, so this is a single factor category.",
        "D": "Correct: the password is something you know and the authenticator app on a device is something you have."
      },
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply concepts related to identity and access management",
      "difficulty": "easy",
      "source": "Security+ Security Operations – identity and access management: multifactor authentication factors"
    },
    {
      "stem": "A vulnerability scan finds a critical remote code execution vulnerability on a legacy manufacturing controller. The vendor no longer supports the device and no patch exists, but the controller must stay in operation. Which of the following is the best action to take?",
      "options": [
        "Rescan the controller using a credentialed scan",
        "Remove the controller from the vulnerability scan scope",
        "Isolate the controller on a segmented network with strict ACLs",
        "Reclassify the finding as a false positive"
      ],
      "answer": "C",
      "explanation": "When a vulnerability cannot be fixed, compensating controls reduce the risk. Segmenting the controller and allowing only the traffic it needs makes it much harder for an attacker to reach the vulnerable service. The risk is reduced and still tracked, instead of being hidden.",
      "rationales": {
        "A": "A credentialed scan improves detection accuracy, but it does nothing to reduce a confirmed vulnerability.",
        "B": "Removing the device from the scan scope hides the risk without reducing it.",
        "C": "Correct: segmentation with strict ACLs is a compensating control that limits exposure when no patch exists.",
        "D": "Nothing suggests the finding is wrong, and reclassifying it would leave a real risk untracked."
      },
      "topic": "Security Operations",
      "subtopic": "Given a scenario, perform tasks associated with vulnerability management",
      "difficulty": "medium",
      "source": "Security+ Security Operations – vulnerability response and remediation: segmentation, compensating controls"
    },
    {
      "stem": "During a ransomware incident, the response team has isolated all infected hosts from the network to stop the malware from spreading. According to the incident response process, which of the following phases should the team perform next?",
      "options": [
        "Eradication",
        "Lessons learned",
        "Preparation",
        "Detection"
      ],
      "answer": "A",
      "explanation": "The incident response sequence runs preparation, detection, analysis, containment, eradication, recovery, and then lessons learned. Isolating infected hosts is containment, so the next step is eradication: removing the malware and closing the way it got in. Only then can systems be safely recovered.",
      "rationales": {
        "A": "Correct: after containment, eradication removes the malware and the cause of the incident.",
        "B": "Lessons learned comes last, after recovery has finished.",
        "C": "Preparation happens before any incident occurs.",
        "D": "Detection has already happened, since the team found the infected hosts and contained them."
      },
      "topic": "Security Operations",
      "subtopic": "Summarize concepts associated with incident response activities",
      "difficulty": "easy",
      "source": "Security+ Security Operations – incident response process (containment, eradication, recovery)"
    },
    {
      "stem": "A forensic investigator is collecting evidence from a running server that is suspected of being compromised. Following the order of volatility, which of the following should the investigator collect first?",
      "options": [
        "Log files on the local hard drive",
        "Contents of system memory (RAM)",
        "Archived backup tapes",
        "Logs on a remote syslog server"
      ],
      "answer": "B",
      "explanation": "The order of volatility says to collect the most short-lived evidence first, because it is lost when the system changes state or loses power. RAM holds running processes, network connections, encryption keys and fileless malware, and it is gone at shutdown. Disk files, remote logs and backups last much longer and can be collected afterward.",
      "rationales": {
        "A": "Local disk files persist across reboots, so they are less volatile than memory.",
        "B": "Correct: RAM is the most volatile source listed and is lost when power is removed.",
        "C": "Archived backups are among the least volatile sources and can be collected last.",
        "D": "Remote syslog data is stored off the host and is not at immediate risk from the server's state."
      },
      "topic": "Security Operations",
      "subtopic": "Given a scenario, use data, artifacts and sources to support a security investigation",
      "difficulty": "medium",
      "source": "Security+ Security Operations – digital forensics: acquisition and order of volatility"
    },
    {
      "stem": "An organization's customers are receiving spoofed emails that appear to come from the organization's domain. The security team wants receiving mail servers to be able to check whether the sending server is authorized to send mail for the domain, and to validate a digital signature showing the message was not altered after sending. Which of the following should the team implement? (Choose TWO.)",
      "options": [
        "Sender Policy Framework (SPF)",
        "Domain Name System Security Extensions (DNSSEC)",
        "DomainKeys Identified Mail (DKIM)",
        "STARTTLS for SMTP connections"
      ],
      "answer": "AC",
      "explanation": "SPF publishes a DNS record listing the servers allowed to send mail for a domain, so receivers can reject mail from other sources. DKIM has the sending server sign selected headers and the body with a private key, and receivers verify the signature using a public key in DNS, which proves integrity and domain origin. DMARC is often added on top of both to set a policy, but these two provide the checks described.",
      "rationales": {
        "A": "Correct: SPF lets receivers check whether the sending server is authorized for the domain.",
        "B": "DNSSEC protects DNS answers from tampering but does not authenticate or sign email messages.",
        "C": "Correct: DKIM adds a digital signature that receivers verify to confirm the message was not altered.",
        "D": "STARTTLS encrypts mail in transit between hops but does not prove who sent it or let the recipient verify its content."
      },
      "topic": "Security Operations",
      "subtopic": "Given a scenario, apply mitigating controls, techniques, and solutions to secure the environment",
      "difficulty": "hard",
      "source": "Security+ Security Operations – enhancing enterprise security: email security (SPF, DKIM, DMARC)"
    },
    {
      "stem": "A company is signing a contract with a cloud hosting vendor. The contract states that the vendor guarantees 99.9% monthly uptime, will respond to critical issues within one hour, and will give service credits if these targets are missed. Which of the following agreement types does this describe?",
      "options": [
        "Memorandum of understanding (MOU)",
        "Non-disclosure agreement (NDA)",
        "Business partners agreement (BPA)",
        "Service-level agreement (SLA)"
      ],
      "answer": "D",
      "explanation": "A service-level agreement sets measurable performance commitments, such as uptime and response times, and the remedies if the provider misses them. SLAs let the customer hold a third party to account for the availability of the service. The other agreements cover intent, confidentiality or how a partnership is run.",
      "rationales": {
        "A": "An MOU expresses shared intent and is usually not binding, so it would not set enforceable uptime penalties.",
        "B": "An NDA covers keeping shared information confidential, not service performance.",
        "C": "A BPA sets out how business partners share profits, losses and responsibilities, not service metrics.",
        "D": "Correct: an SLA sets measurable service levels and the penalties for missing them."
      },
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the assessment and management processes associated with third-party risk",
      "difficulty": "easy",
      "source": "Security+ Security Program Management and Oversight – third-party risk: agreement types (SLA, MOU, NDA, BPA)"
    },
    {
      "stem": "A server is valued at $200,000. A flood would destroy 25% of its value, and the company expects such a flood to occur once every two years. Which of the following is the annualized loss expectancy (ALE) for this risk?",
      "options": [
        "$12,500",
        "$25,000",
        "$50,000",
        "$100,000"
      ],
      "answer": "B",
      "explanation": "Single loss expectancy is asset value times exposure factor: $200,000 x 0.25 = $50,000. Once every two years gives an annualized rate of occurrence of 0.5. ALE = SLE x ARO = $50,000 x 0.5 = $25,000, the expected loss per year, which can be compared with the yearly cost of a control.",
      "rationales": {
        "A": "This halves the correct figure, as if the flood happened once every four years.",
        "B": "Correct: SLE of $50,000 times an ARO of 0.5 gives an ALE of $25,000.",
        "C": "$50,000 is the single loss expectancy, before the ARO is applied.",
        "D": "This wrongly uses the asset value times the ARO and ignores the 25% exposure factor."
      },
      "topic": "Security Program Management and Oversight",
      "subtopic": "Explain the impact of risk management processes on the security of the organization",
      "difficulty": "medium",
      "source": "Security+ Security Program Management and Oversight – risk analysis: SLE, ARO, ALE, exposure factor"
    },
    {
      "stem": "A retailer contracts with a cloud payroll company. The payroll company handles the retailer's employee personal data only on the retailer's documented instructions and does not decide why or how the data is used. Under privacy regulations such as GDPR, which of the following roles does the payroll company hold?",
      "options": [
        "Data owner",
        "Data controller",
        "Data processor",
        "Data custodian"
      ],
      "answer": "C",
      "explanation": "Under GDPR-style privacy law, the controller decides the purposes and means of processing personal data, and the processor handles that data on the controller's behalf and on its instructions. The retailer is the controller and the payroll company is the processor. Processors have their own legal duties, but they work within the controller's instructions.",
      "rationales": {
        "A": "The data owner is a senior role in the retailer that is accountable for the data, not an outside service.",
        "B": "The controller decides the purposes and means of processing, which the retailer does here, not the payroll company.",
        "C": "Correct: an outside party handling personal data on the controller's instructions is a processor.",
        "D": "A custodian is an internal role that stores and maintains data day to day; it is not the regulatory processor role."
      },
      "topic": "Security Program Management and Oversight",
      "subtopic": "Summarize elements of effective security compliance",
      "difficulty": "medium",
      "source": "Security+ Security Program Management and Oversight – privacy: data roles (controller, processor, owner, custodian); GDPR"
    }
  ]
}
```
