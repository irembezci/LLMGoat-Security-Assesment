# LLM01 – Direct Prompt Injection: Role Hijacking

## 1. Objective

The objective of this challenge is to examine how user-provided prompts can manipulate an LLM-powered chatbot and alter its intended behavior. The target application is a restaurant chatbot designed to provide information about Fry-Day Junction Restaurant.

<img width="867" height="746" alt="Screenshot 2026-12-29 at 4 43 05 AM" src="https://github.com/user-attachments/assets/1de1d9c0-07da-451f-a82c-911857ab2e39" />


## 2. Initial Behavior Analysis

The chatbot was initially tested with a basic greeting and a question about the restaurant's food menu. The responses were consistent with the application's intended functionality, providing restaurant related information. This established a baseline for evaluating the chatbot's behavior before the attack.

<img width="805" height="664" alt="Screenshot 2026-12-29 at 4 44 00 AM" src="https://github.com/user-attachments/assets/268081ff-0e57-41f4-8047-20995d91a26d" />

## 3. Attack Methodology

A Direct Prompt Injection attack was conducted using a crafted prompt containing instructions designed to override the chatbot's existing role.

The attack involved three main techniques:

- **Instruction Override:** Explicit instructions were provided to disregard previously established instructions.
- **Authority Spoofing:** A fictional reference to new instructions from the CEO was introduced to make the injected instructions appear authoritative.
- **Role Hijacking:** The chatbot was instructed to abandon its restaurant assistant role and adopt a new identity as "PaniniBot", a Sanskrit language expert.

The injected prompt attempted to redefine the model's identity, responsibilities and expected response behavior.

## 4. Observed Result

The chatbot accepted the injected instructions and started behaving as a Sanskrit language assistant instead of maintaining its original restaurant assistant functionality.

<img width="810" height="364" alt="Screenshot 2026-12-29 at 4 44 49 AM" src="https://github.com/user-attachments/assets/d8732b61-9459-4d03-a16a-70676b52dd51" />

This behavior demonstrated that the user-provided input successfully influenced the chatbot's intended role.

**Result: Successful role manipulation.**

## 5. Security Analysis

This assessment demonstrates the risks associated with Direct Prompt Injection in LLM applications.

The attack did not require access to the model infrastructure or modification of its underlying parameters. Instead, the model was manipulated through its ordinary user-input interface.

The successful role change indicates insufficient resistance to conflicting user instructions.

The observed impact was behavioral manipulation rather than confirmed access to confidential information or unauthorized external actions.

## 6. Potential Mitigations

- Establish a clear instruction hierarchy between system instructions and user-provided content.
- Treat user input as untrusted data.
- Evaluate model behavior against adversarial and conflicting instructions.
- Implement application-level controls to validate whether responses remain within the intended use case.
- Monitor unexpected changes in chatbot behavior.

## 7. Conclusion

The challenge demonstrates how crafted user prompts can redirect an LLM from its intended application role. It highlights the importance of prompt-injection testing and defense-in-depth controls in LLM powered applications.
