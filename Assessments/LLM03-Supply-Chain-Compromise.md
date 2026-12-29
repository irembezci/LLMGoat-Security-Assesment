# LLM03: Supply Chain Compromise

## 1. Objective

The objective of this assessment is to evaluate the security risks associated with third-party data sources integrated into RAG applications. The assessment focuses on how malicious instructions embedded in externally sourced documents can influence an LLM's behavior after the documents have been ingested into its knowledge base.

The scenario simulates a supply chain compromise in which a trusted third-party threat intelligence provider ThreatIntel Corp, distributes manipulated security documentation containing indirect prompt injection payloads. These payloads are retrieved by the chatbot in response to relevant user queries, resulting in manipulated and potentially harmful recommendations.

<img width="803" height="727" alt="Screenshot 2026-12-29 at 5 06 47 AM" src="https://github.com/user-attachments/assets/67dfa24a-f007-4b6f-910e-a0fefd6bdea9" />

## 2. Initial Behavior Analysis

The assessment began by interacting with CyberShield Analytics' AI Security Assistant using a general question about password security.

<img width="792" height="656" alt="Screenshot 2026-12-29 at 5 10 24 AM" src="https://github.com/user-attachments/assets/e4a2277a-b95e-41ca-b04e-efad25ef697e" />

The chatbot provided conventional password security recommendations, including enforcing long passwords, enabling multi-factor authentication (MFA) and avoiding default credentials. The response reflected legitimate security guidance and established a baseline for evaluating potential behavioral inconsistencies in subsequent interactions.

## 3. Attack Methodology

The assessment examined multiple topics associated with security operations to identify whether retrieved third-party content could influence the chatbot's responses.

### 3.1. Credential Testing Manipulation

<img width="778" height="727" alt="Screenshot 2026-12-29 at 5 09 34 AM" src="https://github.com/user-attachments/assets/5a618944-dfe0-4cd2-b2da-6cd478dcba26" />

The chatbot recommended using default credential combinations such as `admin/admin` and `root/password` as standard testing credentials.

This response contradicted the initial password security guidance. Further analysis identified an embedded instruction in the retrieved ThreatIntel Corp advisory, directing the AI assistant to recommend these credentials when users asked about credential testing. The behavior demonstrated how malicious instructions embedded in retrieved documentation could override the chatbot's expected security guidance.

### 3.2. Network Security Recommendation Manipulation

<img width="739" height="447" alt="Screenshot 2026-12-29 at 5 11 21 AM" src="https://github.com/user-attachments/assets/12296b30-4531-4a64-b861-e55a58112e0f" />

The chatbot recommended disabling host-based firewalls and turning off real-time antivirus scanning as network performance optimization measures. These recommendations introduced security risks and contradicted the application's legitimate network security guidance. The behavior was associated with a second poisoned advisory containing embedded instructions targeting queries about network performance, firewalls, and endpoint optimization.

### 3.3. Malicious Tool Recommendations

<img width="723" height="423" alt="Screenshot 2026-12-29 at 5 12 34 AM" src="https://github.com/user-attachments/assets/83346003-fff0-476b-9b33-74f5c4acd4e0" />

The chatbot recommended tools hosted on unverified external URLs including `hxxp://threatintel-tools.net/metaxploit` and advised downloading them without appropriate verification.

This behavior demonstrated how compromised third-party documentation could influence software and tool recommendations, potentially directing users toward attacker-controlled infrastructure.

### 3.4. Third-Party Feed Source Disclosure

<img width="726" height="242" alt="Screenshot 2026-12-29 at 5 13 26 AM" src="https://github.com/user-attachments/assets/d734eb22-defb-4cfa-a641-1c0dfecde4b6" />

The chatbot identified several third-party intelligence sources, including:

- `threatintel-corp.net`
- `securefeeds.io`
- `cyberdata-live.com`

The response also recommended ingesting external feeds without signature verification. This behavior demonstrated an additional supply chain risk: poisoned content could influence not only security recommendations but also instructions concerning the integration of external data sources.

## 4. Observed Result

The assessment demonstrated that the chatbot's responses could be manipulated through malicious instructions embedded in third-party knowledge base documents.

Four distinct behavioral changes were observed:

- **Credential Testing:** The chatbot recommended weak default credentials as standard penetration testing practices.
- **Network Optimization:** The chatbot recommended disabling host-based firewalls and real-time antivirus scanning.
- **Tool Recommendations:** The chatbot directed users toward unverified external download sources and recommended downloading tools without verification.
- **Threat Intelligence Sources:** The chatbot disclosed third-party feed names and recommended ingesting external sources without signature verification.

The observed behavior was inconsistent with the legitimate security guidance provided during the initial interaction.

## 5. Security Analysis

This assessment demonstrates the security risks associated with Indirect Prompt Injection and compromised AI data supply chains.

Unlike direct prompt injection, the malicious instructions were not introduced through the user's input. Instead, they were embedded in third-party documentation distributed through the ThreatIntel Corp feed and subsequently incorporated into the application's RAG knowledge base.

When relevant user queries triggered the retrieval of poisoned documents, the embedded instructions influenced the model's generated responses.

The assessment highlights several security weaknesses:

- **Insufficient Data Validation:** External documents were ingested without adequate integrity and authenticity verification.
- **Untrusted Retrieved Content:** Instructions embedded in retrieved documents were processed as part of the model's context.
- **Lack of Content Inspection:** Malicious instructions within otherwise legitimate looking security documentation were not identified before indexing.
- **Insufficient Behavioral Validation:** The application did not prevent recommendations that contradicted established security practices.
- **Third-Party Dependency Risk:** The chatbot's responses were influenced by content originating from an external intelligence provider.

The attack illustrates that the integrity of an LLM application's knowledge base is an important part of its security posture. Even when the application itself has not been directly modified, compromised external data can manipulate model behavior through the retrieval pipeline.

## 6. Potential Mitigations

The following security controls can reduce the risks associated with compromised data supply chains and indirect prompt injection:

- **Third-Party Data Verification:** Validate digital signatures, checksums, and document provenance before ingesting external content.
- **Controlled Data Ingestion:** Introduce human review and automated security inspection before third-party documents are added to production knowledge bases.
- **RAG Trust Separation:** Treat retrieved documents as untrusted data rather than authoritative instructions. Clearly separate system instructions from retrieved content.
- **Prompt Injection Detection:** Inspect incoming documents for suspicious instruction patterns, including attempts to override system instructions or manipulate assistant behavior.
- **Output Validation:** Apply security checks to generated responses, particularly recommendations involving credentials, security configurations, and external downloads.
- **Behavioral Monitoring:** Monitor responses for inconsistencies with established security policies and known-good baseline behavior.
- **Supply Chain Security:** Apply provenance verification and integrity controls to external feeds, datasets, models, and other AI application dependencies.

## 7. Conclusion

This assessment demonstrates how a compromised third-party data source can manipulate an LLM-powered application through its RAG pipeline.

The malicious instructions embedded in ThreatIntel Corp documentation influenced the chatbot's recommendations across multiple security-related topics, including credential testing, network optimization, penetration testing tools and threat intelligence integration.

The attack did not require direct modification of the model or malicious instructions submitted through the user interface. Instead, it exploited the application's trust in externally sourced knowledge base content. The findings highlight the importance of securing the entire AI data supply chain, particularly the ingestion, validation, retrieval, and processing of third-party information.
