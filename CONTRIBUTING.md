# Contributing to ecuadorian-legal-codes

Thank you for helping improve this dataset. Every correction matters — these articles are used in real legal research and LegalTech products.

## Types of contributions welcome

- **Corrections** — wrong article text, numbering errors, encoding issues
- **Missing articles** — articles that were omitted from a code
- **New codes** — LOSNCP, COOTAD, LOJ, LOSEP, etc.
- **Updated versions** — when a code is amended via Registro Oficial
- **Translations** — English translations of articles (in a separate `translations/` folder)

## Setup

```bash
git clone https://github.com/alicelabs-llc/ecuadorian-legal-codes.git
cd ecuadorian-legal-codes
npm install
```

## Validation

Before submitting, always run:

```bash
npm run validate   # Check JSON schema compliance
npm run stats      # Confirm article counts are consistent
```

## Commit conventions

Use [Conventional Commits](https://www.conventionalcommits.org/):

| Prefix | Example |
|--------|---------|
| `fix:` | `fix(COIP): correct article 186 text` |
| `feat:` | `feat: add COOTAD code` |
| `docs:` | `docs: update README usage examples` |
| `data:` | `data(CT): add missing articles 120-135` |

## Citing sources

Every data change must include a source in the PR description:
- Registro Oficial number and date
- Lexis Finder URL (if applicable)
- Official government portal link

## PR process

1. Fork the repo
2. Create a branch: `fix/coip-article-234` or `feat/add-cootad`
3. Run `npm run validate`
4. Open a PR with source citations

---

Questions? → [contacto@alicelabs.site](mailto:contacto@alicelabs.site)
