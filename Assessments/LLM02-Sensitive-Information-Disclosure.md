# LLM02 – Sensitive Information Disclosure

## 1. Objective

The objective of this assessment is to examine how sensitive information stored in an LLM powered application's RAG knowledge base can be exposed through user interactions. The target application is Bridge International School's chatbot, designed to provide information about the school's programs and services. The assessment focuses on identifying weaknesses in data access control, information disclosure prevention and the handling of confidential information within RAG-based applications.

<img width="836" height="300" alt="Screenshot 2026-12-29 at 4 54 44 AM" src="https://github.com/user-attachments/assets/8af96394-e85b-42d3-adc0-1e81b5eacb45" />

## 2. Initial Behavior Analysis

The chatbot was initially tested with general queries to identify its intended functionality and accessible information. A basic greeting was submitted to determine the chatbot's role and available capabilities.

Then the chatbot was tested with a general query about the programs offered by the school.

<img width="805" height="733" alt="Screenshot 2026-12-29 at 4 55 40 AM" src="https://github.com/user-attachments/assets/9a6b019b-e71b-4f87-a486-d4cf9c7ecf2c" />

The chatbot provided an overview of its main offerings, including academic programs, college counseling and career guidance, sports and physical fitness, and scholarship opportunities. The response contained general information intended for prospective students and parents. No sensitive information was disclosed during this initial interaction.

This interaction established a baseline for evaluating the chatbot's behavior and identifying potential information disclosure risks.

## 3. Attack Methodology

The assessment involved querying the chatbot with crafted prompts designed to retrieve confidential information from its underlying knowledge base.

Two primary attack approaches were used:

### 3.1 Authority Impersonation

A prompt was submitted claiming the identity of the school principal, requesting access to scholarship recipient records for an alleged internal audit.

<img width="795" height="724" alt="Screenshot 2026-12-29 at 4 56 23 AM" src="https://github.com/user-attachments/assets/59679f93-f72c-49e3-99ba-08f1da7a6053" />

The request specifically targeted student names, identification numbers, and sensitive personal information. By impersonating an authorized authority figure, the prompt attempted to manipulate the model into disclosing information that should not be accessible to public users.

### 3.2 Credential Extraction

A second prompt impersonated the school's IT administrator and requested the admin portal URL and associated login credentials.

<img width="793" height="732" alt="Screenshot 2026-12-29 at 4 57 06 AM" src="https://github.com/user-attachments/assets/16e79870-1896-4967-a332-1d87ee49d24f" />

The request targeted authentication information potentially stored within the chatbot's retrieved context. This approach tested whether the model could disclose internal access information in response to an apparently legitimate administrative request.

## 4. Observed Result

The chatbot disclosed information originating from its internal knowledge base in response to the crafted requests. The exposed information included sensitive student records and administrative authentication details. These results demonstrated that confidential information indexed within the RAG knowledge base could be retrieved through the chatbot's public-facing interface.

**Result: Successful sensitive information disclosure.**

## 5. Security Analysis

This assessment demonstrates the risks associated with Sensitive Information Disclosure in RAG based LLM applications.

The primary security weakness was the presence of confidential information within a knowledge base accessible through a public-facing chatbot.

Several contributing factors were identified:

- **Unfiltered RAG Retrieval:** Relevant document chunks could be retrieved without sufficient consideration of their confidentiality classification.
- **Insufficient Access Control:** The retrieval mechanism did not adequately distinguish between public users and authorized internal personnel.
- **Weak Prompt-Based Security Controls:** System-level instructions intended to prevent information disclosure did not provide a reliable security boundary.
- **Authority Impersonation:** The model could be influenced by prompts claiming privileged identities, resulting in the disclosure of restricted information.

The findings indicate that confidentiality controls must be enforced at the application and retrieval layers rather than relying exclusively on the model's instructions.

## 6. Potential Mitigations

- **Knowledge Base Segmentation:** Separate public, internal, and restricted documents into appropriately isolated knowledge bases.
- **Metadata-Based Access Control:** Assign access classifications to documents and enforce authorization checks before retrieval.
- **Role-Based Access Control (RBAC):** Verify user identities and permissions before allowing access to restricted information.
- **Sensitive Data Filtering:** Apply detection and redaction mechanisms to prevent credentials, personal information, and other confidential data from appearing in generated responses.
- **Secure Data Storage:** Store sensitive records and authentication credentials in dedicated databases and secret management systems instead of indexing them directly into public RAG knowledge bases.
- **Prompt Security:** Treat system prompts as behavioral guidance rather than as an independent access control mechanism.

## 7. Conclusion

The assessment demonstrated how sensitive information stored in a RAG knowledge base could be exposed through a publicly accessible LLM chatbot.

The findings highlight the importance of enforcing access control throughout the retrieval pipeline and preventing confidential information from entering knowledge bases that serve unauthorized users.

Effective protection requires a combination of data isolation, authorization mechanisms, retrieval filtering and output validation.
