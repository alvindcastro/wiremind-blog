# wiremind-blog

Engineering journal for [wiremind](https://github.com/alvindcastro/wiremind) — a multi-agent network forensics pipeline that turns raw packet captures into correlated threat timelines.

Built with [Astro](https://astro.build). Deployed to GitHub Pages.

**Live:** https://alvindcastro.github.io/wiremind-blog

---

## Posts

| # | Title | Status |
|---|---|---|
| 1 | Phase 1 — From Raw PCAP to Structured JSON in Go | ✅ published |
| 2 | Phase 2 — Enrichment Pipeline (GeoIP, IOC, Beacon Detection) | coming soon |
| 3 | Phase 3 — LangGraph Agents + MITRE ATT&CK Mapping | coming soon |

---

## Dev

```bash
npm install
npm run dev      # http://localhost:4321/wiremind-blog
npm run build    # output → ./dist
npm run preview  # preview the build locally
```

Deployments are automatic on push to `main` via GitHub Actions.

---

## Stack

- [Astro 4](https://astro.build) — static site generation
- GitHub Pages — hosting
- GitHub Actions — CI/CD
