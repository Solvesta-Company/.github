# Contributing to Solvesta

Solvesta ships across web, mobile, AI, enterprise, e-commerce, and cloud.
Work is owned by **GitHub teams that map 1:1 to ERP departments**.

Arabic: نفس القواعد تنطبق على كل مستودعات المنظمة. التسليم يبدأ من مهمة في نظام Solvesta ERP.

## Teams ↔ ERP

| GitHub team | ERP department | Role |
|---|---|---|
| `@Solvesta-Company/engineering` | DEV | Developers (parent) |
| `@Solvesta-Company/web` | DEV-WEB | Web |
| `@Solvesta-Company/mobile` | DEV-MOB | Mobile |
| `@Solvesta-Company/crm` | DEV / PMO | CRM & ERP product |
| `@Solvesta-Company/salla-themes` | DES | Salla themes |
| `@Solvesta-Company/design` | DES | Design |
| `@Solvesta-Company/qa` | QA | Quality |
| `@Solvesta-Company/pmo` | project_manager | Delivery / reviews |
| `@Solvesta-Company/product` | ADMIN | Product |
| `@Solvesta-Company/sales` | SALES | Sales (read) |
| `@Solvesta-Company/support` | SUP | Support (read) |

Employees request GitHub access from the ERP (`/github` → طلبات الوصول). Approval invites them to the org, their department team, and project repos.

## Delivery workflow

```
ERP Task → Git branch → Pull Request → CODEOWNERS review → merge → QA in ERP → release
```

1. PMO creates a **Task** in Solvesta ERP and assigns a developer.
2. Link the project to `Solvesta-Company/<repo>` from `/github`.
3. From the task: create `feature/…` or `bugfix/…` (never commit on `main` / `develop`).
4. Open a PR with the template. Request review from the owning team.
5. One approving review + CODEOWNERS. Conversations must be resolved.
6. After merge the ERP task moves to QA, then PMO marks delivery.

## Review owners

- Platform / cross-domain → `@Solvesta-Company/engineering`
- CRM / ERP → `@Solvesta-Company/crm`
- Themes / e-commerce → `@Solvesta-Company/salla-themes`
- Design → `@Solvesta-Company/design`
- QA sign-off → `@Solvesta-Company/qa`

## Standards

- No secrets, tokens, or `.env` files.
- User-facing copy: Arabic + English when the product is bilingual.
- Follow conventions already in the target repository.
- Do not add third-party tool attribution in commits, READMEs, or contributor lists.

## Commit style

Prefer short, intent-based messages:

- `feat: ...`
- `fix: ...`
- `docs: ...`
- `chore: ...`
