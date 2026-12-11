# Dissecting Password Spraying Attack using MISP and MITRE ATT&CK

## ABSTRACT
This project, titled "Dissecting Password Spraying Attack using MISP and MITRE ATT&CK," aims to provide a detailed analysis of password spraying attacks by utilizing the capabilities of the Malware Information Sharing Platform (MISP) and the MITRE ATT&CK framework. MISP is an open-source threat intelligence platform designed to facilitate the sharing and analyzing structured threat information. At the same time, MITRE ATT&CK is a comprehensive knowledge base that categorizes adversary tactics and techniques based on real-world observations.

By combining these powerful tools, the project seeks to gather and analyze data related to password spraying attacks, including IP addresses, domains, and hash files. The data is then mapped to the MITRE ATT&CK framework to identify specific tactics and techniques attackers employ. This approach allows for a structured and detailed understanding of the attack vectors and methods used in password-spraying attacks.

The insights gained from this analysis are expected to enhance our understanding of password spraying attacks, identify effective mitigation strategies, and provide valuable recommendations for improving cybersecurity practices. This project demonstrates the effectiveness of integrating MISP and MITRE ATT&CK for advanced threat analysis and contributes to the ongoing efforts to enhance cybersecurity resilience.

## 1. INTRODUCTION
The digital age has woven a complex web of interconnectedness, where our identities and data reside within the virtual realm. Safeguarding these precious assets is a constant battle against a relentless foe: cybercrime. Among the many threats we face, password-spraying attacks stand out as a pervasive and concerning tactic employed by malicious actors.

This report delves into the inner workings of password spraying, using the MITRE ATT&CK framework & MISP as a lens to understand the attacker's perspective. This globally recognized framework catalogs real-world adversary tactics and techniques, providing valuable insight into how password spraying unfolds. A recent incident involving the APT29 group, also known as Cozy Bear or Midnight Blizzard, exemplifies the dangers of this approach. This sophisticated Russian group, believed to target high-profile organizations, allegedly infiltrated a system through compromised credentials. This stark case underscores the critical importance of robust password practices, especially for those with high-level access.

The attackers' suspected methods paint a chilling picture. They may have gained initial access through seemingly legitimate accounts or cunning phishing emails. Once a foothold was established, techniques like account manipulation and password spraying could have been used to maintain persistence on the system. The attackers' ability to remain undetected for a staggering two months emphasizes the need for continuous vigilance.

By thoroughly examining password spraying attacks, we can equip ourselves with the knowledge and tools necessary to fortify our defenses. This report will explore the mechanics of these attacks, the alarming ease with which weak passwords can be compromised, and the tactics attackers employ. Furthermore, we will unveil strategies to create a robust security posture, safeguarding our valuable online presence from the ever-present threat of password spraying.

## 2. LITERATURE REVIEW
Password spraying attacks have emerged as a severe threat in the digital age, exploiting weak credentials to infiltrate many user accounts. We can delve into several vital resources to comprehensively understand this malicious tactic. [1] provides a clear definition of the attack method, differentiating it from brute-force attacks. Unlike brute-force attempts that methodically try every possible password combination against a single account, password spraying utilizes a limited set of commonly used passwords across many accounts. This approach capitalizes on the widespread practice of weak password creation, significantly increasing the attacker's chance of success. The ramifications of successful password spraying are highlighted in [2]. They emphasize the attacker's focus on exploiting reused passwords across various accounts. This underscores the critical role of enforcing solid and unique passwords as a primary defense mechanism.

[3] clarifies the distinction between password spraying and brute-force attacks and explores how attackers might acquire username lists through data breaches or social engineering tactics. Understanding these techniques is crucial for developing targeted defense strategies. For instance, by identifying potential username leaks, organizations can take steps to strengthen account security and prevent attackers from exploiting such vulnerabilities. Furthermore, Kaspersky's analysis explores how password-spraying attacks can be automated using software, allowing attackers to target many accounts efficiently.

While [4] doesn't directly focus on password spraying, it plays a vital role in understanding attacker tactics in general. This comprehensive knowledge base catalogs real-world adversary techniques employed in cyberattacks, including those believed to be used by APT29, a sophisticated Russian group. By incorporating insights from the MITRE ATT&CK framework, security professionals can gain valuable knowledge about the methods used in password spraying attacks, such as leveraging valid accounts or phishing emails to gain initial access and then using password spraying to maintain persistence on the system. This knowledge can then be used to implement appropriate mitigation strategies, such as employing account lockouts after several failed login attempts or enforcing multi-factor authentication for added security.

Furthermore, [8] provides a stark reminder of the consequences of weak password practices. By examining real-world data breach cases, we can witness the prevalence of password spraying and the potential for compromised accounts to be used for further malicious activities. [6] explores the psychology behind password creation and usage. Understanding these factors can be valuable in designing password policies and user education programs. By acknowledging the human tendency to choose weak or reused passwords, organizations can implement strategies that encourage the adoption of strong and unique passwords, significantly reducing the effectiveness of password spraying attacks.

Several resources offer practical guidance on defending against password-spraying attacks. [5] outlines a variety of defense strategies. These include technical controls like rate limiting, password complexity requirements, and user education initiatives to promote vital password hygiene. [7], provides a practical approach to prevention. It emphasizes strong password policies, multi-factor authentication, and security awareness training to educate users about password security best practices. By examining these resources, we gain a comprehensive understanding of password spraying attacks, their potential impact, and the various methods employed by attackers. The literature emphasizes the importance of strong password practices, user education, and a multi-layered defense strategy incorporating technical controls and security awareness training. By adopting these measures, we can significantly reduce the risk of password spraying attacks and safeguard our valuable online presence in the ever-evolving digital landscape.

## 3. METHODOLOGY
#### Phase 1: Requirement Gathering and Analysis
This initial phase focuses on understanding the current scenario, including the security posture and existing vulnerabilities. Discussions are held to identify how MISP (Malware Information Sharing Platform) can be effectively utilized to address these vulnerabilities. This phase sets the foundation for the project by outlining the specific requirements and objectives that will guide the subsequent phases.

#### Phase 2: Data Gathering and Preprocessing
This phase involves the collection of data related to the password spraying attack. The data includes critical elements such as associated IP addresses, domains, and hash files relevant to the attack. Once collected, this data is preprocessed to ensure it is clean, accurate, and ready for further analysis. The preprocessing steps may include filtering, normalization, and data enrichment to facilitate practical analysis.

#### Phase 3: Mapping the Attack using MITRE ATT&CK
In this phase, the techniques used by the attackers are mapped to the MITRE ATT&CK framework. This framework provides a comprehensive matrix of tactics and techniques threat actors use, allowing for a structured understanding of the attack. By mapping the attack to this framework, specific tactics and sub-tactics employed by the attackers are identified, providing valuable insights into their methods and strategies.

#### Phase 4: Analysis using MISP
Utilizing MISP, this phase involves a detailed analysis of the gathered data to extract valuable insights into the tactics, techniques, and procedures (TTPs) used by the threat actor. MISP is a powerful tool for sharing and correlating threat information, helping identify patterns and indicators of compromise. This analysis aids in understanding the attack in-depth and formulating effective defensive measures.

#### Phase 5: Conclusion and Key Contribution
The final phase involves summarizing the findings and drawing conclusions from the analysis. This includes a comprehensive understanding of the password spraying attack, its impact, and the effectiveness of the methods used to dissect it. Key contributions based on the study are highlighted, such as new insights, strategies for mitigation, and recommendations for future research or improvements in security practices. This phase ensures that the project’s outcomes are communicated and can be leveraged to enhance cybersecurity measures.

## 4. REQUIREMENT GATHERING AND ANALYSIS
#### 4.1 Understanding the existing scenario
Password spraying attacks are a typical method threat actors employ to gain unauthorized access to systems and networks. In this analysis, we examine a recent incident of a password spraying attack disclosed by Microsoft in January 2024 and dissect it using the MITRE ATT&CK framework and MISP (Malware Information Sharing Platform).

Microsoft disclosed a concerning security breach involving APT 29, also known as Cozy Bear or Midnight Blizzard (as Microsoft calls them). A Russian sophisticated group used a simple trick called a “Password Spraying Attack” to gain access to a corporate Microsoft cloud tenant. They infiltrated executive and cybersecurity email accounts with compromised credentials and stayed hidden for two months.

Password spraying is a variant of brute force attacks. Traditionally, brute force attacks are carried out by guessing passwords repeatedly in very short periods to gain unauthorized access to an account. It is common for organizations to use countermeasures, such as locking out the user after three to five attempts. During a Password Spraying attack, the attacker tries the same password in multiple accounts before trying another to circumvent common countermeasures (e.g., account locking) [9]. The attacker typically relies on readily available tools and techniques to automate the process, often exploiting weak or default credentials.

#### 4.2 Data Gathering and Preprocessing
In the Data Gathering and Preprocessing phase, we collect and analyze various elements of the password spraying attack, including associated IP addresses, domains, and hash files mentioned below. Gathering IP addresses helps trace the origin and patterns of the attack, revealing potential threat actor locations and suspicious behaviors. Associated domains provide insights into the attackers' infrastructure, such as command and control servers or phishing sites, allowing us to identify links between attack campaigns and uncover organized threat groups. Hash files, which uniquely identify malware or tools used in the attack, are cross-referenced with known malware databases to identify recognized malicious software and understand the attackers' tools and techniques. By preprocessing and normalizing this data, we ensure its accuracy and relevance, creating a robust foundation for subsequent analysis and mapping to the MITRE ATT&CK framework.

#### 4.2.1 Midnight Blizzard Associated IP Addresses:
- 193.36.119.162
- 91.132.139.195
- 141.255.164.11
- 193.36.116.119
- 185.99.133.226
- 5.252.177.21
- 111.90.150.140
- 23.106.123.15
- 111.90.147.248
- 141.255.164.40
- 91.234.254.144
- 31.42.177.78
- 141.255.164.36
- 193.239.84.199
- 193.36.119.184
- 185.66.91.180
- 107.152.35.77
- 111.90.151.120
- 13.57.184.217
- 13.59.205.66

#### 4.2.2 Midnight Blizzard Associated Domains:
- avsvmcloud.com
- literaturaelsalvador.com
- signitivelogics.com
- totalmassasje.no
- 2bdo5s70oc51vu3de3bvrq60eiw.appsync-api.eu-west-1.avsvmcloud.com
- 2e7hv525mpn9uiljt3ev.appsync-api.eu-west-1.avsvmcloud.com
- 7sbvaemscs0mc925tb99.appsync-api.us-west-2.avsvmcloud.com
- 8cngei63kcpgho7kern0le2ve2sn0te2.appsync-api.eu-west-1.avsvmcloud.com
- 8tvp0990935eitt5hjvcbmv.appsync-api.eu-west-1.avsvmcloud.com
- act4fk13agv8olsou30e2st.appsync-api.eu-west-1.avsvmcloud.com
- appsync-api.us-east-1.avsvmcloud.com
- athe4f602s6ce101uj21.appsync-api.eu-west-1.avsvmcloud.com
- gq1h856599gqh538acqn.appsync-api.us-west-2.avsvmcloud.com
- hvpgv9psvq02ffo77et.appsync-api.us-east-2.avsvmcloud.com
- ihvpgv9psvq02ffo77et.appsync-api.us-east-2.avsvmcloud.com
- jbq3rh7rjdghmmcxco0ge2sd.appsync-api.eu-west-1.avsvmcloud.com
- k5kcubuassl3alrf7gm3.appsync-api.eu-west-1.avsvmcloud.com
- ld3iu5dr2341o83hhr5p.appsync-api.eu-west-1.avsvmcloud.com
- mhdosoksaccf9sni9icp.appsync-api.eu-west-1.avsvmcloud.com

#### 4.2.3 Midnight Blizzard Associated File Hashes (SHA256):
- 019085a76ba7126fff22770d71bd901c325fc68ac55aa743327984e89f4b0134
- 0f5d7e6dfdd62c83eb096ba193b5ae394001bac036745495674156ead6557589
- 1817a5bf9c01035bcf8a975c9f1d94b0ce7f6a200339485d8f93859f8f6d730c
- 1cffaf3be725d1514c87c328ca578d5df1a86ea3b488e9586f9db89d992da5c4
- 32519b85c0b422e4656de6e6c41878e95fd95026267daab4215ee59c107d6c77
- 381a3c6c7e119f58dfde6f03a9890353a20badfa1bfa7c38ede62c6b0692103c

#### 4.2.4 Midnight Blizzard Associated File Hashes (SHA1):
- 1acf3108bf1e376c8848fbb25dc87424f2c2a39c
- 1fb12e923bdb71a1f34e98576b780ab2840ba22e
- 2f1a5a7411d015d01aaee4535835400191645023
- 395da6d4f3c890295f7584132ea73d759bd9d094
- 72e5fc82b932c5395d06fd2a655a280cf10ac9aa
- 75af292f34789a1c782ea36c7127bf6106f595e8
- 76640508b1e7759e548771a5359eaed353bf1eec
- 9858d5cb2a6614be3c48e33911bf9f7978b441bf

#### 4.2.5 Midnight Blizzard Associated File Hashes (MD5):
- 1c3b8ae594cb4ce24c2680b47cebf808
- 2c4a910a1299cdae2a4e55988a2f102e
- 56ceb6d0011d87b6e4d7023d7ef85676
- 731d724e8859ef063c03a8b1ab7f81ec
- 846e27a652a5e1bfbd0ddd38a16dc865
- 9466c865f7498a35e4e1a8f48ef1dffd

#### 4.3 Mapping to ATT&CK Framework
The attack analysis revealed several techniques employed by the attacker, each mapped to relevant tactics and sub-tactics in the MITRE ATT&CK framework. Table 1 has been created per the MITRE ATT&CK framework. Fig 1 shows mapping to the framework, which serves as a globally accessible repository of adversary tactics and techniques derived from real-world observations. The SVR represents Russia's civilian foreign intelligence agency.

| Tactics | Techniques | Procedure |
| --- | --- | --- |
| Reconnaissance | T1595.002: Active Scanning: Vulnerability Scanning | SVR threat actors search for exploits that are publicly accessible |
|Initial Access | T1078.004: Valid Accounts: Cloud Accounts | The SVR utilizes stolen login credentials to infiltrate cloud service accounts, including active and inactive user accounts |
| Persistence | T1098.005: Account Manipulation: Device Registration | After gaining access to accounts, the SVR tries to register their device on the cloud tenant |
| Credential Access | T1110: Brute Force: Password Spraying | The SVR employs password spraying and brute force tactics as an initial method of infecting systems |
| Credential Access | T1528: Steal Application Access Token | The SVR uses stolen access tokens to log in to accounts without passwords |
| Credential Access | T1621: Multi-Factor Authentication Request Generation | The SVR repeatedly sends MFA requests to the victim's device until the victim accepts the notification, granting the SVR access to the account |
| Command and Control | T1090.002: Proxy: External Proxy | The SVR uses open proxies in residential IP ranges to mimic expected IP address pools in access logs |

<img width="2047" height="1581" alt="framework" src="https://github.com/user-attachments/assets/511f6723-5092-410f-a357-d6fee54b94bd" />

By mapping the attack techniques to the MITRE ATT&CK framework, we gain a structured understanding of the attacker's tactics and their corresponding sub-tactics. This mapping facilitates threat analysis, detection, and response by aligning observed behaviors with known attack patterns.

#### 4.4 Analysing the Threat using MISP
Analyzing the APT29 (Advanced Persistent Threat 29) password spraying attack in Microsoft using MISP (Malware Information Sharing Platform) involves several steps and methodologies:

**Data Collection**: As mentioned above, the initial step involves collecting relevant data associated with the attack. This includes hash files (MD5, SHA1, SHA256) of malicious files or artifacts, domain names possibly used in the attack, and source IP addresses involved.

**Threat Intelligence Integration**: MISP is a platform for sharing threat intelligence between cybersecurity professionals and organizations. Once data is collected, it can be incorporated into MISP to fulfill its potential in analytics and operations.

**Correlation and Analysis**: Within MISP, the collected data is correlated and analyzed to identify patterns, similarities, and connections between different attack elements. This involves looking for commonalities in the hash files, identifying any relationships between the source IP addresses and the targeted domains, and determining the scope and scale of the attack.

**Indicator Enrichment**: MISP can update indicators using contextual information from various sources, including threat feeds, vulnerability databases, and other threat intelligence systems. It helps in understanding the attack and its implications in depth.

**TTP (Tactics, Techniques, and Procedures) Mapping**: To analyze the APT29 password spraying attack, it is necessary to map observed behavior and signals to known TTPs associated with this group of threats. Defenders can anticipate their next moves and reinforce their defenses by understanding their structure, mechanisms, and techniques.

**Sharing and Collaboration**: Its ability to facilitate information sharing and collaboration among cybersecurity professionals is one of its key features. The findings can be shared with other MISP organizations and communities, enabling a collective response.

## 5. Result and Findings
