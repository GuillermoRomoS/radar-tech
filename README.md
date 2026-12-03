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

**Última edición · Latest issue: [2026-12-03](digests/2026/2026-12-03.md)** — 18 elementos/items

**🤖 Robótica · Robotics**
- [SafeWorld collaborates with NVIDIA to further safety testing for robotics](https://www.therobotreport.com/safeworld-collaborates-with-nvidia-to-further-safety-testing-for-robotics/) — *The Robot Report*
- [Enchanted Tools enters liquidation, seeks buyer](https://www.therobotreport.com/enchanted-tools-enters-liquidation-seeks-buyer/) — *The Robot Report*
- [RealSense left one big company. Why is it joining another?](https://www.therobotreport.com/realsense-left-one-big-company-why-is-it-joining-another/) — *The Robot Report*

**🚀 Espacio · Space**
- [Expedition 74 Crew Reflects on Mission, Honors Teams on Earth](https://www.nasa.gov/centers-and-facilities/johnson/expedition-74-crew-reflects-on-mission-honors-teams-on-earth/) — *NASA · News Releases*
- [Approach Above Africa](https://www.nasa.gov/image-article/approach-above-africa/) — *NASA · News Releases*
- [NASA Data Captures El Niño’s Kelvin Waves Off California Coastline](https://www.nasa.gov/missions/swot/nasa-data-captures-el-ninos-kelvin-waves-off-california-coastline/) — *NASA · News Releases*

**💻 Informática · Computing**
- [With a Counterexample, Mathematicians Show That It’s an Unfair World](https://www.quantamagazine.org/with-a-counterexample-mathematicians-show-that-its-an-unfair-world-20261202/) — *Quanta Magazine · Computer Science*

**🧠 Inteligencia artificial · Artificial intelligence**
- [Beers: Unlocking Pixel-Space Generation in Pretrained Vision-Language Model](https://arxiv.org/abs/2612.03216) — *Hugging Face Daily Papers*
- [3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities](https://arxiv.org/abs/2612.01413) — *Hugging Face Daily Papers*
- [MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution](https://arxiv.org/abs/2611.36706) — *Hugging Face Daily Papers*

**Archivo reciente · Recent archive:** [2026-12-03](digests/2026/2026-12-03.md) · [2026-12-01](digests/2026/2026-12-01.md) · [2026-11-30](digests/2026/2026-11-30.md) · [2026-11-29](digests/2026/2026-11-29.md) · [2026-11-28](digests/2026/2026-11-28.md) · [2026-11-27](digests/2026/2026-11-27.md) · [2026-11-26](digests/2026/2026-11-26.md) · [2026-11-25](digests/2026/2026-11-25.md) · [2026-11-24](digests/2026/2026-11-24.md) · [2026-11-23](digests/2026/2026-11-23.md)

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
