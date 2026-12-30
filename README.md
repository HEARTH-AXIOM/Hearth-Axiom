# Axiom (by Hearth)

**Axiom** is an invite-only, defensive cybersecurity AI assistant developed by **Hearth**. Powered by our custom fine-tuned model (**Axiom v1**), Axiom helps authorized developers, security engineers, and SOC analysts accelerate defensive workflows—including static source-code auditing, vulnerability triage, CVE root-cause analysis, log review, and secure patch remediation.

---

## Core Capabilities (Defensive Focus)
- **Static Code Auditing & Patch Generation:** Identifies common security flaws (e.g., injection, auth bypass, memory safety issues) and generates clean, verifiable remediation diffs.
- **Vulnerability & CVE Triage:** Breaks down CVE advisories, maps affected dependencies, and prioritizes remediation steps.
- **Log & Incident Analysis:** Assists defenders in parsing system logs, stack traces, and suspicious telemetry during incident response.
- **Authorized-Use Governance:** Built strictly for defensive engineering and authorized testing on owned or explicitly permitted systems.

---

## Architecture Overview
- **Web Platform (`Axiom`):** Next.js (TypeScript) frontend and API gateway with role-based access control (RBAC), gated user onboarding, and immutable prompt/response audit logging.
- **Inference Engine (`Axiom v1`):** Self-hosted open-weight Mixture-of-Experts (MoE) model deployed on isolated serverless GPU infrastructure with streaming SSE responses.
- **Security Posture:** Enforces phishing-resistant MFA, short-lived credentials (zero static API keys), strict input sanitization, and comprehensive audit trails.

---

## Development Roadmap
- [ ] **Phase 0:** System architecture, database schema, and gated access state machine setup
- [ ] **Phase 1:** Core web application, authentication, admin approval dashboard, and immutable audit logging
- [ ] **Phase 2:** Defensive dataset curation, evaluation benchmarks, and QLoRA fine-tuning pipeline for **Axiom v1**
- [ ] **Phase 3:** Serverless GPU deployment and closed beta onboarding for vetted security researchers

---

## Legal & Responsible Use
Axiom is designed exclusively for legal, defensive cybersecurity engineering and authorized security assessments. Unauthorized testing or malicious use is strictly prohibited.
