## 2024-05-23 - Update Mechanism Integrity Gap
**Vulnerability:** The application downloads and executes an installer (`-Setup.exe`) from GitHub Releases without verifying its digital signature or checksum.
**Learning:** Relying solely on HTTPS transport security is insufficient for software updates, as it doesn't protect against compromised release assets or mirror attacks (if mirrors were used).
**Prevention:** Implement checking of the file size (as a minimum) and ideally verify a cryptographic signature (e.g., Authenticode or a detached GPG signature) before execution.
