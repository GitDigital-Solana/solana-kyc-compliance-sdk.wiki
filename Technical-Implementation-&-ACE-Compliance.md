 # 📄 Wiki Page 3: Technical Implementation & ACE Compliance
### Agave 2.0 Optimization
As of the 2026 upgrade, all GitDigital programs are optimized for **ACE (Asynchronous Compliance Enforcement)**.
### Performance Benchmarks
To maintain sub-800ms finality, the following constraints are enforced:
 * **Zero-Copy Memory:** All state structs use #[account(zero_copy)]. This allows the program to point directly to the account data in memory without the overhead of copying/deserialization, saving ~40,000 Compute Units (CU) per call.
 * **Fixed-Sized Arrays:** We have eliminated Vec<u8> in favor of [u8; 64]. This prevents heap allocation, which is a major source of "Jitter" in high-traffic 2026 slot windows.
 * **CU Budgeting:**
   * **Transfer Hook:** Target < 180,000 CU.
   * **Asset Recovery:** Target < 250,000 CU (inclusive of multisig checks).
### Directory Map
 * /programs/solana-kyc-sdk/src/lib.rs: The core logic and entry points.
 * /programs/solana-kyc-sdk/src/state.rs: The POD (Plain Old Data) structures for zero-copy.
 * /sdk/transfer-hook-helper.ts: The client-side library for wallet integration.
**Would you like me to generate the "Request for Participation" document next, to help you recruit the Legal and Auditor roles?**
