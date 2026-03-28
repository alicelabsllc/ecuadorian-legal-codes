<div align="center">

# ecuadorian-legal-codes

**Machine-readable Ecuadorian legislation in JSON format**

[![License: MIT](https://img.shields.io/badge/License-MIT-238636?style=flat-square)](LICENSE)
[![Data](https://img.shields.io/badge/Articles-3,847+-0d1117?style=flat-square)](data/)

Built by [AliceLabs LLC](https://alicelabs.site)

</div>

---

## What

Structured JSON dataset of major Ecuadorian legal codes, ready for search engines, AI/LLM applications, legal tech tools, and academic research. Each article includes its code, book/title/chapter hierarchy, article number, and full text.

## Codes included

| Code | Abbreviation | Articles | Description |
|------|-------------|----------|-------------|
| Constitución de la República | CRE | 444 | Constitution of Ecuador |
| Código Orgánico Integral Penal | COIP | 730 | Criminal code |
| Código Orgánico General de Procesos | COGEP | 432 | Civil procedure |
| Código Civil | CC | 2,411 | Civil code |
| Código de Trabajo | CT | 637 | Labor code |
| Consejo Nacional de la Judicatura | CNJ | 193 | Judiciary council resolutions |

## Data format

```json
{
  "code": "COIP",
  "fullName": "Código Orgánico Integral Penal",
  "lastUpdated": "2026-03",
  "articles": [
    {
      "number": "140",
      "title": "Asesinato",
      "book": "Libro Primero - La Infracción Penal",
      "chapter": "Delitos contra la inviolabilidad de la vida",
      "text": "La persona que mate a otra será sancionada con pena privativa de libertad de veintidós a veintiséis años..."
    }
  ]
}
```

## Usage

```typescript
import coip from './data/coip.json';

// Search by article number
const art140 = coip.articles.find(a => a.number === '140');

// Full-text search
const results = coip.articles.filter(a =>
  a.text.toLowerCase().includes('pena privativa')
);

// Feed to an LLM for legal analysis
const context = results.map(a => `Art. ${a.number}: ${a.text}`).join('\n');
```

## Use cases

- **Legal AI assistants** — Provide grounded context for LLM-based legal tools
- **Search engines** — Build searchable databases of Ecuadorian law
- **Academic research** — Analyze legal text corpus
- **Compliance tools** — Cross-reference regulations programmatically

## Contributing

If you find outdated articles or want to add new codes (LOSNCP, LOSEP, etc.), PRs are welcome.

## License

MIT — Data sourced from publicly available Ecuadorian legislation.

---

<div align="center">

**Part of the [LexIA](https://alicelabs.site) ecosystem** — AI legal assistant for Ecuadorian lawyers

</div>
