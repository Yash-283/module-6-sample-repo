## Enterprise Usage Policy

- **Telemetry Endpoints:** Only designated enterprise security or compliance leads may approve telemetry endpoints. All telemetry integrations must be reviewed and documented.
- **PII Handling:** Do not log or transmit personally identifiable information (PII). If PII is unavoidable, apply redaction or cryptographic hashing before storage or transmission.
- **Exception Requests:** To request exceptions to these policies, submit a formal request to your enterprise security team with justification and mitigation steps.
- **Automated Scanning:** All code must pass automated static analysis and software composition analysis (SCA) scans before merging to main branches.
- **Retention and Logging:** Logs must not retain sensitive data and should follow your organization's retention policies. Access to logs must be restricted and auditable.

