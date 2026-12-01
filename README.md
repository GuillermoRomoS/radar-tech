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

**Última edición · Latest issue: [2026-12-01](digests/2026/2026-12-01.md)** — 28 elementos/items

**🤖 Robótica · Robotics**
- [Shared-Policy Dual-Humanoid Object Carrying via an End-to-End Whole-Body Control Pipeline](https://arxiv.org/abs/2611.37971) — *arXiv cs.RO (Robotics)*
- [Watch, Learn, Assist: Unlocking Autonomous Prosthetic Manipulation via Imitation Learning](https://arxiv.org/abs/2611.37972) — *arXiv cs.RO (Robotics)*
- [Robot Operator: Social Robot Based on Large Language Model and Machine Learning for Real-time Phone Fraud Prevention](https://arxiv.org/abs/2611.37973) — *arXiv cs.RO (Robotics)*

**🚀 Espacio · Space**
- [NASA Launches Foundation Model to Support Medical Research](https://science.nasa.gov/science-research/biological-foundation-model-open-source/) — *NASA · News Releases*
- [What’s Up: December 2026 Skywatching Tips from NASA](https://science.nasa.gov/solar-system/skywatching/skywatching-tips/whats-up-december-2026-skywatching-tips-from-nasa/) — *NASA · News Releases*
- [Hubble Spots Sea of Stars](https://www.nasa.gov/image-article/hubble-spots-sea-of-stars/) — *NASA · News Releases*

**💻 Informática · Computing**
- [AWS Bets Formal Logic Can Keep AI Agents in Line](https://spectrum.ieee.org/aws-greenlight-formal-logic-agents) — *IEEE Spectrum · Computing*

**🧠 Inteligencia artificial · Artificial intelligence**
- [When Does Temporal Grounding Help Video Reasoning?](https://arxiv.org/abs/2611.37452) — *Hugging Face Daily Papers*
- [Semantic Forcing: Unfolding Semantic Evolution for Streaming Interactive Video Generation](https://arxiv.org/abs/2611.41909) — *Hugging Face Daily Papers*
- [GuaVAE: Guidance-Aligned End-to-End VAE Training for Latent Diffusion](https://arxiv.org/abs/2611.41506) — *Hugging Face Daily Papers*

**Archivo reciente · Recent archive:** [2026-12-01](digests/2026/2026-12-01.md) · [2026-11-30](digests/2026/2026-11-30.md) · [2026-11-29](digests/2026/2026-11-29.md) · [2026-11-28](digests/2026/2026-11-28.md) · [2026-11-27](digests/2026/2026-11-27.md) · [2026-11-26](digests/2026/2026-11-26.md) · [2026-11-25](digests/2026/2026-11-25.md) · [2026-11-24](digests/2026/2026-11-24.md) · [2026-11-23](digests/2026/2026-11-23.md) · [2026-11-22](digests/2026/2026-11-22.md)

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
