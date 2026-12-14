# PR-GUARD 🛡️
**AI-assisted secure code review pipeline for pull requests**

PR-GUARD adds automated security checks to the pull request workflow. Every PR is scanned for insecure code, leaked secrets, vulnerable dependencies and risky infrastructure-as-code. An LLM then turns the raw findings into a clear, actionable review comment, and high-severity issues block the merge.

The goal is to **replace manual security checkpoints with automation** ("shift left") while treating AI as an assistant that never makes the final decision.

---

## How it works

```
Developer opens Pull Request
            │
            ▼
   GitHub Actions workflow
            │
   ┌────────┼─────────┬──────────┬──────────┐
   ▼        ▼         ▼          ▼          ▼
Semgrep   Bandit   Gitleaks    Trivy     Checkov
 (SAST)   (SAST)   (secrets)   (SCA/     (Terraform
                               image)     IaC)
   └────────┴─────────┴──────────┴──────────┘
            │
            ▼
  collect.py → normalise findings into one schema
            │
            ├──► Security gate: HIGH finding → build fails
            │
            ▼
  ai_review.py → LLM reviews diff + findings
            │      (schema-validated JSON output)
            ▼
  Review comment posted on the PR
```

---

## Security design for the AI layer

PR content is **untrusted input**. Anyone who opens a PR controls the diff the LLM reads, so the AI step is built with these controls:

| Risk | Control |
|---|---|
| Prompt injection hidden in code/comments | Diff is passed as clearly delimited data, separate from system instructions |
| Insecure output handling | Model output must match a strict JSON schema; invalid output is rejected |
| Excessive agency | The AI can only **comment**. It cannot approve, merge or execute code |
| Unreliable decisions | Pass/fail is decided by deterministic scanner results, not the LLM |
| Secret exposure | Detected secrets are masked before any data is sent to the LLM |

Mapped to the [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/).

---

## Tech stack

| Area | Tools |
|---|---|
| CI/CD | GitHub Actions |
| SAST | Semgrep, Bandit |
| Secret scanning | Gitleaks |
| Dependency & container scanning | Trivy |
| IaC scanning | Checkov (Terraform) |
| Orchestration | Python 3.11 |
| AI review | OpenAI API |
| Integration | GitHub REST API |

---

## Project status

| Component | Status |
|---|---|
| Vulnerable demo app for testing | 🔄 In progress |
| Semgrep + Bandit + Gitleaks in pipeline | 🔄 In progress |
| Trivy dependency & Dockerfile scanning | 📋 Planned |
| Checkov Terraform scanning | 📋 Planned |
| Findings normaliser + severity gate | 📋 Planned |
| LLM review with schema validation | 📋 Planned |
| Automated PR comment | 📋 Planned |

---

## Repository structure

```
pr-guard/
├── .github/workflows/pr-guard.yml   # CI pipeline
├── demo_app/                        # Intentionally vulnerable code for testing
├── infra/                           # Intentionally misconfigured Terraform
├── scripts/
│   ├── collect.py                   # Merge scanner output + enforce gate
│   └── ai_review.py                 # LLM review + PR comment
└── README.md
```

> ⚠️ `demo_app/` and `infra/` contain **deliberately insecure** code so the scanners have something to detect. Do not reuse them.

