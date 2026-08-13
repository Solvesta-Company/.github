# Solvesta work schema

Source of truth for how people, teams, and deliveries connect:

1. **ERP departments** in Solvesta (`departments.github_team_slug`)
2. **GitHub teams** in [Solvesta-Company](https://github.com/Solvesta-Company)
3. **Project repositories** linked from `/github` in the ERP

## Org rules

- Default repository permission: **read**
- Members **cannot** create repositories (admins / PMO only)
- Teams are **closed** (visible to org members)
- Protected default branches require PR + 1 review + CODEOWNERS

## Path

Employee joins department in ERP
→ submits GitHub username
→ admin approves in `/github`
→ invited to org + department team + project repos
→ works via `/dev-workflow` (branch → PR → review)
→ QA and release stay on the ERP task/project

See [CONTRIBUTING.md](CONTRIBUTING.md).
