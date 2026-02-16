# CLAUDE.md — SEO-Audit Repository Guide

## Project Overview

**Claude SEO** (v1.1.0) is a comprehensive, multi-skill SEO analysis platform built for Claude Code. It provides 12 specialized skills, 6 parallel subagents, Python utility scripts, and 40+ schema templates for performing technical SEO audits, content quality reviews, schema validation, performance analysis, and AI search optimization.

**Repository:** `AgriciDaniel/claude-seo`
**License:** MIT

## Repository Structure

```
SEO-Audit/
├── seo/                        # Main orchestrator skill (entry point)
│   ├── SKILL.md                  # Router/dispatcher for all /seo commands
│   └── references/               # On-demand reference data
│       ├── cwv-thresholds.md     # Core Web Vitals metrics
│       ├── eeat-framework.md     # E-E-A-T evaluation criteria
│       ├── quality-gates.md      # Content minimums & thresholds
│       └── schema-types.md       # Schema.org types + deprecations
│
├── skills/                     # 12 specialized sub-skills
│   ├── seo-audit/SKILL.md       # Full website audit (up to 500 pages)
│   ├── seo-page/SKILL.md        # Single page analysis
│   ├── seo-technical/SKILL.md   # 8-category technical audit
│   ├── seo-content/SKILL.md     # E-E-A-T & content quality
│   ├── seo-schema/SKILL.md      # Schema detection & generation
│   ├── seo-images/SKILL.md      # Image optimization
│   ├── seo-sitemap/SKILL.md     # Sitemap analysis/generation
│   ├── seo-geo/SKILL.md         # AI Overviews / GEO optimization
│   ├── seo-plan/SKILL.md        # Strategic SEO planning
│   │   └── assets/              # 6 industry templates (saas, local-service,
│   │                            #   ecommerce, publisher, agency, generic)
│   ├── seo-programmatic/SKILL.md    # Programmatic SEO at scale
│   ├── seo-competitor-pages/SKILL.md # "X vs Y" comparison pages
│   └── seo-hreflang/SKILL.md       # Hreflang/i18n validation
│
├── agents/                     # 6 parallel subagents for full audits
│   ├── seo-technical.md          # Crawlability, indexability, security
│   ├── seo-content.md            # E-E-A-T, readability, thin content
│   ├── seo-schema.md             # Schema detection & validation
│   ├── seo-sitemap.md            # Sitemap structure & quality
│   ├── seo-performance.md        # Core Web Vitals measurement
│   └── seo-visual.md             # Screenshots & mobile testing
│
├── scripts/                    # Python utilities
│   ├── fetch_page.py             # HTTP fetch with proper headers
│   ├── parse_html.py             # BeautifulSoup SEO data extraction
│   ├── analyze_visual.py         # Visual analysis utility
│   └── capture_screenshot.py     # Playwright screenshot capture
│
├── hooks/                      # Git/validation hooks
│   ├── pre-commit-seo-check.sh   # Pre-commit validation
│   └── validate-schema.py        # JSON-LD schema validation
│
├── schema/
│   └── templates.json            # 40+ schema.org JSON-LD templates
│
├── docs/                       # Documentation
│   ├── ARCHITECTURE.md           # System design & orchestration flow
│   ├── COMMANDS.md               # Complete command reference
│   ├── INSTALLATION.md           # Setup instructions
│   ├── MCP-INTEGRATION.md        # External API integrations
│   └── TROUBLESHOOTING.md        # Common issues & fixes
│
├── pdf/
│   └── google-seo-reference.md   # Google SEO best practices
│
├── install.sh                  # Bash installer (Unix/macOS)
├── install.ps1                 # PowerShell installer (Windows)
├── uninstall.sh                # Uninstall script
├── requirements.txt            # Python dependencies (CVE-hardened)
├── CHANGELOG.md                # Version history
├── TODO.md                     # Deferred roadmap items
└── README.md                   # Feature overview
```

## Tech Stack

- **Skill definitions:** Markdown with YAML frontmatter (Claude Code skill spec)
- **Scripts & hooks:** Python 3.8+
- **HTML parsing:** BeautifulSoup 4 + lxml
- **HTTP client:** requests
- **Screenshots:** Playwright (optional Chromium)
- **Image processing:** Pillow
- **Schema validation:** Custom Python validator (`hooks/validate-schema.py`)
- **Installation:** Bash/PowerShell scripts, pip for Python deps

## Architecture

### Skill-Agent Orchestration

```
seo/SKILL.md (router)
  ├── Routes /seo <command> to the matching sub-skill
  └── Full audit delegates to 6 subagents in parallel:
        seo-technical, seo-content, seo-schema,
        seo-sitemap, seo-performance, seo-visual
```

- **Main SKILL.md** is the entry point and router (~130 lines)
- **Sub-skills** (in `skills/`) contain domain-specific analysis logic
- **Subagents** (in `agents/`) run concurrently during full audits
- **Reference files** (in `seo/references/`) are loaded on-demand to avoid context bloat

### SEO Health Score (0–100)

| Category              | Weight |
|-----------------------|--------|
| Technical SEO         | 25%    |
| Content Quality       | 25%    |
| On-Page SEO           | 20%    |
| Schema/Structured Data| 10%    |
| Performance (CWV)     | 10%    |
| Images                | 5%     |
| AI Search Readiness   | 5%     |

### Quality Gates

The system enforces safeguards against scaled abuse:
- **Location pages:** Warning at 30+, hard stop at 50+
- **Programmatic pages:** Warning at 100+, hard stop at 500+
- Schema deprecation awareness (HowTo, FAQ rich result restrictions)
- Thin content detection per page type

## Key SEO Standards (Current as of Feb 2026)

- **Core Web Vitals:** LCP < 2.5s, INP < 200ms (FID removed Sept 2024), CLS < 0.1
- **E-E-A-T:** Updated per Dec 2025 QRG — now applies to ALL competitive queries, not just YMYL
- **Mobile-First Indexing:** 100% complete since July 2024
- **Schema.org:** v29.4 with deprecation tracking
- **AI Search:** Brand mentions 3× more predictive than backlinks; passage-level citability at 134–167 words

## Development Conventions

### File Naming & Organization

- All skill definitions use `SKILL.md` with YAML frontmatter
- Subagent definitions are plain markdown in `agents/`
- Python scripts go in `scripts/`, hooks in `hooks/`
- Industry-specific templates go in the relevant skill's `assets/` directory
- Reference data that skills load on-demand goes in `seo/references/`

### Adding a New Sub-Skill

1. Create `skills/seo-<name>/SKILL.md` with valid YAML frontmatter
2. Add routing logic to `seo/SKILL.md` for the new command
3. If it needs a parallel agent, create `agents/seo-<name>.md` with tool declarations
4. Update `docs/COMMANDS.md` with usage examples
5. Update `install.sh` / `install.ps1` to copy the new files

### Adding Schema Templates

- Add JSON-LD templates to `schema/templates.json`
- Track deprecation status in `seo/references/schema-types.md`
- Validate with `hooks/validate-schema.py`

### Python Scripts

- Target Python 3.8+ compatibility
- Dependencies go in `requirements.txt` with minimum version pins
- Keep CVE awareness in mind — pin to patched versions
- Scripts are utilities invoked by skills, not standalone CLI tools

### Documentation

- `docs/ARCHITECTURE.md` for system design changes
- `docs/COMMANDS.md` for new commands or changed behavior
- `CHANGELOG.md` for version history (follow existing format)
- `TODO.md` for deferred/low-priority items

## Dependencies (Security-Hardened)

All Python dependencies are pinned to CVE-patched minimums:

| Package        | Min Version | Key CVE Fix                        |
|----------------|-------------|------------------------------------|
| urllib3        | ≥ 2.6.3     | CVE-2026-21441 (CVSS 8.9)         |
| lxml           | ≥ 6.0.2     | CVE-2025-24928                     |
| Pillow         | ≥ 12.1.0    | CVE-2025-48379                     |
| Playwright     | ≥ 1.56.0    | CVE-2025-59288                     |
| requests       | ≥ 2.32.4    | CVE-2024-47081, CVE-2024-35195    |
| beautifulsoup4 | ≥ 4.12.0    | —                                  |
| validators     | ≥ 0.22.0    | —                                  |

## Optional MCP Integrations

The platform supports external data via Model Context Protocol servers:
- **Ahrefs** — Backlink analysis, domain rating
- **Semrush** — Keyword data, traffic estimates
- **Google Search Console** — Indexing status, search performance
- **PageSpeed Insights** — Lab & field CWV data
- **DataForSEO** — SERP analysis, keyword clustering

See `docs/MCP-INTEGRATION.md` for setup instructions.

## Common Commands

```
/seo audit <url>          # Full website audit with parallel subagents
/seo page <url>           # Single page analysis
/seo technical <url>      # Technical SEO audit (8 categories)
/seo content <url>        # E-E-A-T & content quality review
/seo schema <url>         # Schema detection, validation, generation
/seo images <url>         # Image optimization audit
/seo sitemap <url>        # Sitemap analysis or generation
/seo geo <url>            # AI search / GEO optimization
/seo plan <url>           # Strategic SEO roadmap
/seo programmatic <url>   # Programmatic SEO guidance
/seo competitors <url>    # Comparison page generation
/seo hreflang <url>       # Hreflang/i18n validation
```

## Testing

- **Pre-commit hooks:** `hooks/pre-commit-seo-check.sh` runs validation before commits
- **Schema validation:** `hooks/validate-schema.py` validates JSON-LD against schema.org
- No formal test framework currently — testing is done via manual skill invocation
- Deferred test improvements tracked in `TODO.md`

## Deferred Roadmap (TODO.md)

- Fake freshness detection (flagging updated dates with unchanged content)
- Mobile content parity checks
- Discover Core Update optimization (clickbait detection)
- Brand mention analysis (programmatic implementation)
