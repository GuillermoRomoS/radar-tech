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

**Última edición · Latest issue: [2026-12-20](digests/2026/2026-12-20.md)** — 12 elementos/items

**🚀 Espacio · Space**
- [APOD: 2026 December 20 – Solstice: A Year of California Sunsets](https://science.nasa.gov/image-article/apod-2026-december-20-solstice-a-year-of-california-sunsets/) — *NASA · News Releases*
- [Space Station Festivities](https://www.nasa.gov/image-article/space-station-festivities/) — *NASA · News Releases*
- [NASA’s Dragonfly Gears Up to Probe Titan, Element by Element](https://science.nasa.gov/directorates/smd/nasas-dragonfly-gears-up-to-probe-titan-element-by-element/) — *NASA · News Releases*

**💻 Informática · Computing**
- [California Compels Big Tech to Label Media to Reveal Deepfakes](https://spectrum.ieee.org/california-deepfake-law) — *IEEE Spectrum · Computing*

**🧠 Inteligencia artificial · Artificial intelligence**
- [StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130) — *Hugging Face Daily Papers*
- [Can Text-LLMs Directly Read and Write Audio? A Cross-Domain Auditory Check-up for Frontier Models](https://arxiv.org/abs/2612.22854) — *Hugging Face Daily Papers*
- [ActAlign: Action-Aware Representation Alignment for Generalizable Vision-Language-Action Models](https://arxiv.org/abs/2612.21677) — *Hugging Face Daily Papers*

**Archivo reciente · Recent archive:** [2026-12-20](digests/2026/2026-12-20.md) · [2026-12-19](digests/2026/2026-12-19.md) · [2026-12-18](digests/2026/2026-12-18.md) · [2026-12-17](digests/2026/2026-12-17.md) · [2026-12-16](digests/2026/2026-12-16.md) · [2026-12-14](digests/2026/2026-12-14.md) · [2026-12-13](digests/2026/2026-12-13.md) · [2026-12-12](digests/2026/2026-12-12.md) · [2026-12-11](digests/2026/2026-12-11.md) · [2026-12-10](digests/2026/2026-12-10.md)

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
