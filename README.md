# 📡 Radar Tech: robótica, espacio, informática e IA

**ES** · Un radar diario y **verificable** de lo que se publica en robótica, espacio, informática e inteligencia artificial: artículos de investigación (arXiv, Hugging Face Papers), fuentes oficiales (NASA, ESA, Google DeepMind) y medios especializados (IEEE Spectrum, The Robot Report, Quanta). Además, una **edición editorial** con análisis crítico.

**EN** · A daily, **verifiable** radar of new work in robotics, space, computing and AI: research papers, official sources and specialised media, plus an **editorial issue** with critical analysis.

[![Radar diario](https://github.com/GuillermoRomoS/radar-tech/actions/workflows/radar.yml/badge.svg)](https://github.com/GuillermoRomoS/radar-tech/actions/workflows/radar.yml)
· 🌐 **[Web con buscador · Searchable site](https://guillermoromos.github.io/radar-tech/)** · 📰 [Ediciones editoriales · Editorials](editorial/) · 🗂️ [Archivo diario · Daily archive](digests/) · 🔔 [RSS](feed.xml)

## Principios · Principles

| | ES | EN |
|---|---|---|
| 🔗 | Cada elemento enlaza a su fuente original. | Every item links to its original source. |
| 🧾 | Los extractos del digest son **literales**: no se generan con IA. | Digest excerpts are **verbatim**, not AI-generated. |
| 🔍 | Las ediciones editoriales separan **hechos** de **análisis** y señalan las discrepancias entre fuentes. | Editorials separate **facts** from **analysis** and flag source discrepancies. |
| 🟢🟡 | Se distingue entre fuente primaria y medio especializado. | Primary vs. secondary sources are labelled. |
| 🛠️ | Solo Python estándar y GitHub Actions: coste 0 €. | Standard-library Python + GitHub Actions: zero cost. |

## Hoy en el radar · Today on the radar

<!-- RADAR:START -->

**Última edición · Latest issue: [2026-12-16](digests/2026/2026-12-16.md)** — 51 elementos/items

**🤖 Robótica · Robotics**
- [Human-Robot Collaboration Performance and Failure Taxonomy in Generative Visuomotor Models](https://arxiv.org/abs/2612.19197) — *arXiv cs.RO (Robotics)*
- [Online RL Must Earn Control of the Robot](https://arxiv.org/abs/2612.19296) — *arXiv cs.RO (Robotics)*
- [Robotic Reward-R1: RL-Based Reward Model Training for World-Model-Driven VLA Policy](https://arxiv.org/abs/2612.19314) — *arXiv cs.RO (Robotics)*

**🚀 Espacio · Space**
- [Making an Impact: Johnson Recognizes Fall 2026 Interns and Mentors](https://www.nasa.gov/centers-and-facilities/johnson/making-an-impact-johnson-recognizes-fall-2026-interns-and-mentors/) — *NASA · News Releases*
- [NASA Sets Coverage for Crew-13 Dragon Space Station Relocation](https://www.nasa.gov/news-release/nasa-sets-coverage-for-crew-13-dragon-space-station-relocation/) — *NASA · News Releases*
- [Great Egret at NASA Kennedy](https://www.nasa.gov/image-article/great-egret-at-nasa-kennedy/) — *NASA · News Releases*

**💻 Informática · Computing**
- [The Solution to AI Slop Code May Be Formal Verification](https://spectrum.ieee.org/formal-verification-code) — *IEEE Spectrum · Computing*

**🧠 Inteligencia artificial · Artificial intelligence**
- [OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics](https://arxiv.org/abs/2612.18501) — *Hugging Face Daily Papers*
- [ArcheOne-3D: Grounding Any 3D Object in the Wild](https://arxiv.org/abs/2612.19038) — *Hugging Face Daily Papers*
- [NexTron: Next-Generation Training Engine for Frontier Models](https://arxiv.org/abs/2612.20313) — *Hugging Face Daily Papers*

**Archivo reciente · Recent archive:** [2026-12-16](digests/2026/2026-12-16.md) · [2026-12-14](digests/2026/2026-12-14.md) · [2026-12-13](digests/2026/2026-12-13.md) · [2026-12-12](digests/2026/2026-12-12.md) · [2026-12-11](digests/2026/2026-12-11.md) · [2026-12-10](digests/2026/2026-12-10.md) · [2026-12-09](digests/2026/2026-12-09.md) · [2026-12-08](digests/2026/2026-12-08.md) · [2026-12-07](digests/2026/2026-12-07.md) · [2026-12-06](digests/2026/2026-12-06.md)

<!-- RADAR:END -->

## Cómo funciona · How it works

```
sources.json ──► radar.py ──► digests/AAAA/AAAA-MM-DD.md
 (12 feeds)      │  ├─ RSS 2.0 / Atom / API Hugging Face
                 │  ├─ ventana de 48 h + deduplicación (data/seen.json)
                 │  ├─ arXiv: solo envíos nuevos (announce_type = new)
                 │  └─ README.md (este bloque) + feed.xml + data/latest.json
digests/ + editorial/ ──► build_site.py ──► site/index.html (GitHub Pages, buscador)
GitHub Actions (cron diario 05:17 UTC) ──► commit automático + despliegue de la web
```

```bash
python radar.py --dry-run          # previsualizar sin escribir · preview only
python radar.py                    # generar la edición de hoy · build today's issue
python build_site.py               # web estática en site/ · static site in site/
python -m unittest discover -s tests   # tests
```

Para añadir una fuente basta con editar [`sources.json`](sources.json): nombre, URL, tipo (`rss`/`atom`/`hf_daily`), categoría (`robotica`/`espacio`/`informatica`/`ia`), naturaleza (`research`/`news`/`official`) y límite diario.

## Fuentes · Sources

| Área | Fuentes |
|---|---|
| 🤖 Robótica | arXiv cs.RO · IEEE Spectrum Robotics · The Robot Report |
| 🚀 Espacio | NASA · ESA · IEEE Spectrum Aerospace · arXiv astro-ph.IM |
| 💻 Informática | IEEE Spectrum Computing · Quanta Magazine CS |
| 🧠 IA | Hugging Face Daily Papers · Google DeepMind · IEEE Spectrum AI |

## Licencia · License

Código bajo MIT ([LICENSE](LICENSE)). Los textos editoriales propios se publican bajo CC BY 4.0. Los títulos y extractos citados pertenecen a sus autores y fuentes, y aquí solo se citan y enlazan.

Autor · Author: **Guillermo Romo Sánchez**, estudiante de Robótica e IA (UCJC). ¿Has visto un error? [Abre un issue](../../issues).
