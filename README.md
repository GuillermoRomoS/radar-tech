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

**Última edición · Latest issue: [2026-12-09](digests/2026/2026-12-09.md)** — 26 elementos/items

**🤖 Robótica · Robotics**
- [Awomo-0.5 Technical Report](https://arxiv.org/abs/2612.11741) — *arXiv cs.RO (Robotics)*
- [ThermoWeaver: Thermal Data Policies for Task-Valid Manipulation Data](https://arxiv.org/abs/2612.11780) — *arXiv cs.RO (Robotics)*
- [Governed Autonomous Nanoindentation on a Commercial Instrument with Large Language Model Agents](https://arxiv.org/abs/2612.11787) — *arXiv cs.RO (Robotics)*

**🚀 Espacio · Space**
- [A Colorful View from the International Space Station](https://www.nasa.gov/image-article/a-colorful-view-from-the-international-space-station/) — *NASA · News Releases*
- [NASA Missions Benefit US Economy with Jobs, New Technologies](https://www.nasa.gov/news-release/nasa-missions-benefit-us-economy-with-jobs-new-technologies/) — *NASA · News Releases*
- [NASA’s Europa Clipper Snaps Earth Images on Way to Jupiter’s Icy Moon](https://www.nasa.gov/missions/europa-clipper/nasas-europa-clipper-snaps-earth-images-on-way-to-jupiters-icy-moon/) — *NASA · News Releases*

**🧠 Inteligencia artificial · Artificial intelligence**
- [ECOS: Exploration-Calibrated On-Policy Self-Distillation](https://arxiv.org/abs/2612.09310) — *Hugging Face Daily Papers*
- [Armil: Verifiable Recursive Self-Improvement of AI Infrastructure](https://arxiv.org/abs/2612.11567) — *Hugging Face Daily Papers*
- [RSI-Exam 1.0: Benchmarking Recursive Self-Improvement through Executable Research](https://arxiv.org/abs/2612.12838) — *Hugging Face Daily Papers*

**Archivo reciente · Recent archive:** [2026-12-09](digests/2026/2026-12-09.md) · [2026-12-08](digests/2026/2026-12-08.md) · [2026-12-07](digests/2026/2026-12-07.md) · [2026-12-06](digests/2026/2026-12-06.md) · [2026-12-05](digests/2026/2026-12-05.md) · [2026-12-04](digests/2026/2026-12-04.md) · [2026-12-03](digests/2026/2026-12-03.md) · [2026-12-01](digests/2026/2026-12-01.md) · [2026-11-30](digests/2026/2026-11-30.md) · [2026-11-29](digests/2026/2026-11-29.md)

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
