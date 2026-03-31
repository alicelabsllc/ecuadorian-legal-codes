# ecuadorian-legal-codes

**Machine-readable Ecuadorian legislation in JSON**

[![License: MIT](https://img.shields.io/badge/License-MIT-238636?style=flat-square)](LICENSE)
[![Articles](https://img.shields.io/badge/Articles-3%2C847%2B-0d1117?style=flat-square)](/)
[![Codes](https://img.shields.io/badge/Codes-6-0077cc?style=flat-square)](/)

Structured JSON dataset of Ecuador's primary legal codes — built for programmatic querying, LLM fine-tuning, legal research tools, and compliance systems.

---

## Included codes

| Code | Name | Articles |
|------|------|----------|
| `COIP` | Código Orgánico Integral Penal | ~760 |
| `COGEP` | Código Orgánico General de Procesos | ~350 |
| `CC` | Código Civil | ~2,400 |
| `CT` | Código del Trabajo | ~650 |
| `CRE` | Constitución de la República del Ecuador | ~444 |
| `CNJ` | Código de la Niñez y Adolescencia | ~398 |

> **3,847+ articles** across all codes, updated to reflect the versions in official Registro Oficial publications.

---

## Data structure

Each code is a JSON file with the following shape:

```json
{
  "code": "COIP",
  "name": "Código Orgánico Integral Penal",
  "version": "2014-02-10",
  "source": "Registro Oficial Suplemento 180",
  "articles": [
    {
      "id": "COIP-001",
      "number": "1",
      "title": "Finalidad",
      "book": "I",
      "title_section": "Disposiciones Generales",
      "text": "Este Código tiene como finalidad normar el poder punitivo del Estado...",
      "tags": ["finalidad", "poder-punitivo", "principios"]
    }
  ]
}
```

### Article fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Unique article identifier (`CODE-NNN`) |
| `number` | `string` | Official article number |
| `title` | `string` | Article heading (if present) |
| `book` | `string` | Book / Part grouping |
| `title_section` | `string` | Section title |
| `text` | `string` | Full article text |
| `tags` | `string[]` | Normalized topic tags |

---

## Usage examples

### Node.js — search by keyword

```typescript
import coip from './data/COIP.json'

const results = coip.articles.filter(article =>
  article.text.toLowerCase().includes('peculado')
)

console.log(`Found ${results.length} articles mentioning 'peculado'`)
// → Found 4 articles mentioning 'peculado'
```

### Python — query by article number

```python
import json

with open('data/CC.json') as f:
    cc = json.load(f)

article = next(a for a in cc['articles'] if a['number'] == '1463')
print(article['text'])
```

### LLM context injection

```typescript
import cre from './data/CRE.json'

const rights = cre.articles.filter(a => a.tags.includes('derechos'))

const context = rights
  .map(a => `Art. ${a.number} CRE: ${a.text}`)
  .join('\n\n')

// Inject `context` into your LLM system prompt
```

---

## Use cases

- **LegalTech / LexIA** — RAG retrieval over Ecuadorian law
- **Compliance systems** — programmatic lookup of labor or criminal statutes
- **Legal research** — full-text search across all codes at once
- **Education** — structured dataset for law students and researchers
- **NLP / fine-tuning** — legal language model training data

---

## File layout

```
data/
  COIP.json
  COGEP.json
  CC.json
  CT.json
  CRE.json
  CNJ.json
scripts/
  validate.ts     # JSON schema validation
  stats.ts        # Article count per code
```

---

## Data quality & sources

All articles are sourced from official Ecuadorian Registro Oficial publications and the [Lexis Finder](https://www.lexis.com.ec/) legal database. Article texts are normalized to UTF-8 and validated against a shared JSON schema.

If you find an error (missing article, wrong text, outdated version), please open an [issue](https://github.com/alicelabs-llc/ecuadorian-legal-codes/issues/new?template=bug_report.md).

---

## Contributing

Contributions welcome: corrections, missing articles, new codes (LOSNCP, COOTAD, etc.).

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — free to use, modify, and build on.

Data is derived from public domain official government publications of Ecuador.

---

**Part of the AliceLabs LegalTech toolkit**  
[alicelabs.site](https://alicelabs.site) · [contacto@alicelabs.site](mailto:contacto@alicelabs.site)
