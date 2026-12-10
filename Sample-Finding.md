# Sample Finding (Deloitte-Style Structure)

## Finding
Administrative interfaces are reachable without multi-factor authentication.

## Impact
If an administrator account is compromised (phishing, password reuse, or credential leak), an attacker gains high-privilege access with no additional barrier. This increases the likelihood of large-scale data exposure, system misuse, or ransomware deployment.

## Context
Password-only authentication for privileged access is a well-known weakness. MFA significantly raises the cost of account takeover.

## Recommendation
1. Enforce MFA on all administrative and privileged access paths.
2. Prefer phishing-resistant MFA where feasible.
3. Review and reduce the number of standing admin accounts.
4. Monitor failed and successful privileged logins.

## Priority
High

---

This is the standard of clarity and structure I aim for in all written findings.
