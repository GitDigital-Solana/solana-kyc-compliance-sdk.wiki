Welcome to the solana-kyc-compliance-sdk wiki!
**GitDigital Solana KYC SDK** repository.
## 📄 Wiki Page 1: The Role of "Gems" (Automated Guardians)
### Overview
In the GitDigital ecosystem, **Gems** are specialized AI-native agents (running locally via Termux/Ollama) that serve as pre-verification layers for our 2-of-3 Multisig recovery process. They ensure that human signers only interact with pre-validated, compliant transactions.
### ⚖️ The Legal Oracle Gem
The Legal Oracle is an automated bridge between legacy legal documentation and on-chain execution.
 * **Trigger:** Detection of an AssetRecoveryClawback instruction.
 * **Verification Logic:** 1.  Extracts the legal_case_id from the transaction.
   2.  Locates the corresponding PDF court order in the secure GitDigital vault.
   3.  Performs a cryptographic hash check: 
   .
   4.  Uses a local LLM to verify the presence of "Authorization for Asset Seizure" and the "Colorado District Court" seal.
 * **Output:** Generates a Validation Certificate for the human Legal Counsel to review before signing.
### 🔍 The Physical Auditor Gem
The Auditor Gem ensures the economic stability of the Funding OS and prevents governance attacks.
 * **Monitoring:** Continuous tracking of the Open Collective fiat bridge and Solana treasury.
 * **Risk Assessment:** * **Green:** Request is < 5% of TVL and matches an existing governance proposal.
   * **Yellow:** Request is 5-15% of TVL; requires secondary manual audit.
   * **Red:** Request > 15% of TVL; automatic circuit breaker activation.
 * **Action:** Signs the transaction only after the "Treasury Health Check" passes.
#