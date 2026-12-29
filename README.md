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

**Última edición · Latest issue: [2026-12-29](digests/2026/2026-12-29.md)** — 23 elementos/items

**🤖 Robótica · Robotics**
- [Trust Rules as Explicit MPC: Three Thresholds Match Receding-Horizon Control of Drone Search Fleets](https://arxiv.org/abs/2612.41474) — *arXiv cs.RO (Robotics)*
- [LyapEvolve: Recursive LLM Self-Improvement via Feedback Prompting for Lyapunov-Based Control Synthesis](https://arxiv.org/abs/2612.41600) — *arXiv cs.RO (Robotics)*
- [Nonlinear Periodic Dynamics of Magnetic Soft Robotic Structures via Discrete Differential Geometry and Harmonic Balance Method](https://arxiv.org/abs/2612.41612) — *arXiv cs.RO (Robotics)*

**🚀 Espacio · Space**
- [APOD: 2026 December 29 – The Rings and Moons of Uranus](https://science.nasa.gov/image-article/apod-2026-december-29-the-rings-and-moons-of-uranus/) — *NASA · News Releases*
- [Counting Down to 2027: Three](https://science.nasa.gov/earth/earth-observatory/counting-down-to-2027-three/) — *NASA · News Releases*
- [NASA, Artemis Accords Partners Build Momentum for Lunar Exploration](https://www.nasa.gov/organizations/oiir/artemis-accords/nasa-artemis-accords-partners-build-momentum-for-lunar-exploration/) — *NASA · News Releases*

**💻 Informática · Computing**
- [Brain-Like Computing Is Coming to Consumers in 2027](https://spectrum.ieee.org/neuromorphic-gadgets) — *IEEE Spectrum · Computing*

**🧠 Inteligencia artificial · Artificial intelligence**
- [LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex](https://arxiv.org/abs/2612.44721) — *Hugging Face Daily Papers*
- [Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation](https://arxiv.org/abs/2612.45387) — *Hugging Face Daily Papers*
- [TerraWeld: Persistent 3D Worlds from Imperfect Generated Views](https://arxiv.org/abs/2612.42213) — *Hugging Face Daily Papers*

**Archivo reciente · Recent archive:** [2026-12-29](digests/2026/2026-12-29.md) · [2026-12-28](digests/2026/2026-12-28.md) · [2026-12-27](digests/2026/2026-12-27.md) · [2026-12-26](digests/2026/2026-12-26.md) · [2026-12-25](digests/2026/2026-12-25.md) · [2026-12-24](digests/2026/2026-12-24.md) · [2026-12-23](digests/2026/2026-12-23.md) · [2026-12-22](digests/2026/2026-12-22.md) · [2026-12-21](digests/2026/2026-12-21.md) · [2026-12-20](digests/2026/2026-12-20.md)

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
