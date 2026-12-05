# Portfolio release plan

Status: planning; source evidence review pending.

## Content architecture
- Clinical Trials: trial design, CDISC, statistical programming, endpoint verification, regulatory deliverables.
- Real-World Evidence: observational design, causal inference, survival analysis, population data, safety and effectiveness.
- Shared capabilities: reproducible analytics, validation, documentation and quality control.

## Evidence gates
Maintain a private evidence register with source, date, claim, role, verification status and publication permission. Distinguish studies, submissions, products and deliverables. Do not publish unverified metrics or confidential source materials. Use synthetic or approved examples only.

## Release gates
1. Obtain authorized source materials and confirm the canonical production source repository.
2. Preserve existing navigation, language support, styling and access controls.
3. Review content and test responsive layout, navigation, translations and access control in a non-public preview.
4. Review changes before merging into the production branch.
5. Verify Cloudflare deployment, domain routing and access controls; retain rollback capability.

No production changes or source-data import are authorized by this planning document alone.
