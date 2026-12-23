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

**Última edición · Latest issue: [2026-12-23](digests/2026/2026-12-23.md)** — 24 elementos/items

**🤖 Robótica · Robotics**
- [Scaling Reinforcement Learning in World Models for Generalist Embodied Agents](https://arxiv.org/abs/2612.35592) — *arXiv cs.RO (Robotics)*
- [Reactive Control for Discrete Action Vision-Language Navigation: Bridging CoT-VLN Planners and Safe Execution](https://arxiv.org/abs/2612.35640) — *arXiv cs.RO (Robotics)*
- [Continuous Force-Torque Sensor Bias Estimation Integrated With Payload Identification](https://arxiv.org/abs/2612.35689) — *arXiv cs.RO (Robotics)*

**🚀 Espacio · Space**
- [APOD: 2026 December 23 – The Missing Corpse in SNR G156.2+5.7](https://science.nasa.gov/image-article/apod-2026-december-23-the-missing-corpse-in-snr-g156-25-7/) — *NASA · News Releases*
- [NASA Sets Artemis III Short Stack Rollout, Tanking Test Coverage](https://www.nasa.gov/news-release/nasa-sets-artemis-iii-short-stack-rollout-tanking-test-coverage/) — *NASA · News Releases*
- [NASA to Cover US Spacewalks to Fix Thermal Issue, Replace Pump Module](https://www.nasa.gov/news-release/nasa-to-cover-us-spacewalks-to-fix-thermal-issue-replace-pump-module/) — *NASA · News Releases*

**💻 Informática · Computing**
- [Can Microfluidics Solve the Biggest Data Center Cooling Challenges?](https://spectrum.ieee.org/ai-data-center-microfluidics-cooling) — *IEEE Spectrum · Computing*
- [AI’s Next New Thing Could Be an Old Idea](https://spectrum.ieee.org/recurrent-neural-network) — *IEEE Spectrum · Computing*
- [India’s Voter Roll Digitization Tests the Limits of Trust in Tech](https://spectrum.ieee.org/india-sir-voter-rolls-algorithms) — *IEEE Spectrum · Computing*

**🧠 Inteligencia artificial · Artificial intelligence**
- [WorkX: A Privacy-first and Cost-efficient AI Assistant](https://arxiv.org/abs/2612.36899) — *Hugging Face Daily Papers*
- [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://arxiv.org/abs/2612.35593) — *Hugging Face Daily Papers*
- [Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](https://arxiv.org/abs/2612.35514) — *Hugging Face Daily Papers*

**Archivo reciente · Recent archive:** [2026-12-23](digests/2026/2026-12-23.md) · [2026-12-22](digests/2026/2026-12-22.md) · [2026-12-21](digests/2026/2026-12-21.md) · [2026-12-20](digests/2026/2026-12-20.md) · [2026-12-19](digests/2026/2026-12-19.md) · [2026-12-18](digests/2026/2026-12-18.md) · [2026-12-17](digests/2026/2026-12-17.md) · [2026-12-16](digests/2026/2026-12-16.md) · [2026-12-14](digests/2026/2026-12-14.md) · [2026-12-13](digests/2026/2026-12-13.md)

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
