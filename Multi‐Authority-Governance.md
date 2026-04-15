# 📄 Wiki Page 2: 2-of-3 Multi-Authority Governance
### The Trust Model
To comply with the **Colorado Digital Token Act § 11-56-103**, no single entity—including the Founder—has the power to unilaterally move user funds. We utilize a programmatic 2-of-3 threshold.
| Authority | Key Holder | Primary Responsibility |
|---|---|---|
| **Registry Authority** | RickCreator87 | Technical maintenance & badge issuance. |
| **Legal Counsel** | Sarah Chen, Esq. | Verification of court orders and regulatory compliance. |
| **Physical Auditor** | Financial Co-Founder | Treasury management and Open Collective bridging. |
### Recovery Flow
 1. **Initiation:** A clawback is requested with a 32-byte legal_case_id.
 2. **First Signer:** Usually the **Registry Authority** (Founder) initiates the transaction.
 3. **Automated Audit:** The **Gems** perform background checks (Document hash & Treasury health).
 4. **Second Signer:** Either **Legal Counsel** or the **Auditor** provides the final signature based on the Gem's recommendation.
 5. **Execution:** The Solana runtime validates the signatures and moves the assets to the designated destination_account.