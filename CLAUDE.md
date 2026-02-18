# CLAUDE.md — Claude SEO

This file provides guidance for AI assistants working on the **Claude SEO** codebase — a comprehensive SEO analysis skill for Claude Code.

---

## Project Overview

Claude SEO is a Claude Code skill collection that provides full-spectrum SEO analysis via slash commands. It orchestrates 12 specialized sub-skills and 6 subagents for parallel analysis, producing scored reports with prioritized action plans.

**Current version:** 1.1.0 (February 2026)
**Repository:** `github.com/AgriciDaniel/claude-seo`
**Entry point:** `seo/SKILL.md` (installed to `~/.claude/skills/seo/SKILL.md`)

---

## Repository Structure

```
SEO-Audit/
├── seo/                        # Main orchestrator skill
│   ├── SKILL.md                # Entry point — routing, scoring, quality gates
│   └── references/             # On-demand reference data (load lazily)
│       ├── cwv-thresholds.md   # Core Web Vitals thresholds and measurement
│       ├── eeat-framework.md   # E-E-A-T evaluation criteria (Sept 2025 QRG)
│       ├── quality-gates.md    # Content length minimums, uniqueness thresholds
│       └── schema-types.md     # Schema.org types with deprecation status
│
├── skills/                     # Sub-skills (one directory per skill)
│   ├── seo-audit/SKILL.md      # Full site audit with parallel subagent delegation
│   ├── seo-page/SKILL.md       # Deep single-page analysis
│   ├── seo-technical/SKILL.md  # Technical SEO (8 categories)
│   ├── seo-content/SKILL.md    # E-E-A-T and content quality
│   ├── seo-schema/SKILL.md     # Schema.org detection, validation, generation
│   ├── seo-images/SKILL.md     # Image optimization analysis
│   ├── seo-sitemap/SKILL.md    # Sitemap analysis and generation
│   ├── seo-geo/SKILL.md        # GEO / AI Overviews optimization
│   ├── seo-plan/               # Strategic planning with industry templates
│   │   ├── SKILL.md
│   │   └── assets/             # Industry-specific templates
│   │       ├── saas.md
│   │       ├── ecommerce.md
│   │       ├── local-service.md
│   │       ├── publisher.md
│   │       ├── agency.md
│   │       └── generic.md
│   ├── seo-programmatic/SKILL.md   # Programmatic SEO analysis and planning
│   ├── seo-competitor-pages/SKILL.md # "X vs Y" comparison page generation
│   └── seo-hreflang/SKILL.md   # Hreflang/i18n SEO audit and generation
│
├── agents/                     # Subagent definitions for parallel audit
│   ├── seo-technical.md        # Crawlability, indexability, security, CWV
│   ├── seo-content.md          # E-E-A-T, readability, thin content
│   ├── seo-schema.md           # Schema detection, validation, generation
│   ├── seo-sitemap.md          # Sitemap structure and coverage
│   ├── seo-performance.md      # Core Web Vitals measurement
│   └── seo-visual.md           # Screenshots, mobile testing, above-fold
│
├── scripts/                    # Python utility scripts
│   ├── fetch_page.py           # HTTP page fetcher with redirect tracking
│   ├── parse_html.py           # HTML parser for SEO data extraction
│   ├── capture_screenshot.py   # Playwright screenshot tool
│   └── analyze_visual.py       # Visual analysis (above-fold, mobile, fonts)
│
├── hooks/                      # Claude Code automation hooks
│   ├── pre-commit-seo-check.sh # Pre-commit validation for HTML files
│   └── validate-schema.py      # Post-edit schema validation
│
├── schema/
│   └── templates.json          # Ready-to-use JSON-LD schema snippets
│
├── pdf/
│   └── google-seo-reference.md # Google SEO quick-reference guide
│
├── docs/                       # Developer documentation
│   ├── ARCHITECTURE.md
│   ├── INSTALLATION.md
│   ├── MCP-INTEGRATION.md
│   └── TROUBLESHOOTING.md
│
├── requirements.txt            # Python dependencies (CVE-aware pinning)
├── install.sh                  # Unix/macOS one-command installer
├── install.ps1                 # Windows PowerShell installer
├── uninstall.sh                # Removal script
├── CHANGELOG.md                # Version history (semantic versioning)
└── TODO.md                     # Deferred items from research audits
```

---

## Component Formats

### Skills (`SKILL.md`)

Every skill file uses YAML frontmatter followed by Markdown instructions:

```yaml
---
name: seo-example
description: >
  When to use this skill. Include activation keywords and concrete use cases.
  This field is used by Claude Code to match user intent (up to 1024 chars).
allowed-tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
---

# Skill Title

Instructions...
```

Key rules:
- `name` must be unique and match the directory name
- `description` is used for routing — include activation keywords
- `allowed-tools` restricts which tools the skill can use

### Subagents (`agents/*.md`)

```yaml
---
name: seo-agentname
description: One-line description of what this agent specializes in.
tools: Read, Bash, Write, Glob, Grep
---

Agent instructions...
```

Key rules:
- `tools` is a comma-separated list (not a YAML list)
- Agents are spawned in parallel during `/seo audit`
- Each agent produces a structured sub-report consumed by the orchestrator

### Reference Files

Static reference data in `seo/references/` and `skills/seo-plan/assets/`. Load on-demand — never pre-load all references at skill startup to keep context lean.

---

## File Naming Conventions

| Type | Pattern | Example |
|------|---------|---------|
| Skill | `skills/seo-{name}/SKILL.md` | `skills/seo-audit/SKILL.md` |
| Main skill | `seo/SKILL.md` | (fixed path) |
| Subagent | `agents/seo-{name}.md` | `agents/seo-technical.md` |
| Reference | `{topic}.md` | `cwv-thresholds.md` |
| Script | `{action}_{target}.py` | `fetch_page.py` |
| Industry template | `{industry}.md` | `saas.md` |

---

## Orchestration Flow

### `/seo audit` (parallel subagents)

```
User: /seo audit https://example.com
         │
         ▼
    seo/SKILL.md (orchestrator)
         │
         ├─ Detect business type (SaaS / local / ecommerce / publisher / agency)
         │
         ├─ Spawn 6 subagents in parallel:
         │   ├── seo-technical   → crawlability, indexability, security, CWV
         │   ├── seo-content     → E-E-A-T, thin content, readability
         │   ├── seo-schema      → detection, validation, recommendations
         │   ├── seo-sitemap     → structure, coverage, quality gates
         │   ├── seo-performance → LCP, INP, CLS measurements
         │   └── seo-visual      → screenshots, mobile, above-fold
         │
         └─ Aggregate → SEO Health Score (0-100) → Prioritized report
```

### Individual commands

For any command other than `audit`, the orchestrator routes directly to the matching sub-skill without spawning subagents.

---

## Python Scripts

All scripts in `scripts/` are standalone CLI tools used by skills internally:

| Script | Purpose | Key dependency |
|--------|---------|----------------|
| `fetch_page.py` | Fetch HTML with redirect tracking | `requests` |
| `parse_html.py` | Extract SEO signals from HTML | `beautifulsoup4`, `lxml` |
| `capture_screenshot.py` | Desktop + mobile screenshots | `playwright` (optional) |
| `analyze_visual.py` | Above-fold, mobile, font analysis | `playwright` (optional) |

**Usage pattern:**
```bash
python3 scripts/fetch_page.py https://example.com --output page.html
python3 scripts/parse_html.py page.html --json
python3 scripts/analyze_visual.py https://example.com
```

Scripts output to stdout, metadata/errors to stderr. Playwright scripts degrade gracefully when the browser is not installed.

---

## Python Dependencies

Dependencies are in `requirements.txt` with CVE-aware version pinning:

```
beautifulsoup4>=4.12.0,<5.0.0
requests>=2.32.4,<3.0.0         # CVE-2024-47081, CVE-2024-35195 fixes
lxml>=6.0.2,<7.0.0              # CVE-2025-24928 + libxml2 patches
playwright>=1.56.0,<2.0.0       # CVE-2025-59288 fix (macOS)
Pillow>=12.1.0,<13.0.0          # CVE-2025-48379 fix
urllib3>=2.6.3,<3.0.0           # CRITICAL: CVE-2026-21441 (CVSS 8.9)
validators>=0.22.0,<1.0.0
```

**When updating dependencies:** Always check for new CVEs before relaxing minimum versions. Keep upper bounds to prevent breaking API changes. Note security fixes in `CHANGELOG.md`.

---

## Development Workflows

### Adding a New Sub-Skill

1. Create `skills/seo-{newskill}/SKILL.md` with proper YAML frontmatter
2. Write `name` as `seo-{newskill}` matching the directory
3. Write descriptive `description` with activation keywords
4. Add instructions in the Markdown body
5. Register the new skill in `seo/SKILL.md` under `## Sub-Skills` and the routing table
6. Update `README.md` commands table
7. Add to `uninstall.sh` removal list

### Adding a New Subagent

1. Create `agents/seo-{newagent}.md` with correct frontmatter (`name`, `description`, `tools`)
2. Use `tools: Read, Bash, Write, Glob, Grep` (comma-separated, not YAML list)
3. Write specialized analysis instructions
4. Reference the new agent in `seo/SKILL.md` under `## Subagents` and in `skills/seo-audit/SKILL.md`

### Adding a New Reference File

1. Create the file in `seo/references/` (for core data) or `skills/seo-plan/assets/` (for plan templates)
2. Reference it in the relevant skill with a load-on-demand instruction
3. Do NOT pre-load it at skill startup

### Modifying SEO Rules or Thresholds

- **Core Web Vitals thresholds** → `seo/references/cwv-thresholds.md`
- **Schema deprecations** → `seo/references/schema-types.md`
- **E-E-A-T criteria** → `seo/references/eeat-framework.md`
- **Quality gate thresholds** → `seo/references/quality-gates.md`
- Always update `CHANGELOG.md` for any threshold or rule change

### Releasing a New Version

1. Update `CHANGELOG.md` with a new `## [X.Y.Z] - YYYY-MM-DD` section
2. Follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format
3. Update the `<!-- Updated: YYYY-MM-DD -->` comment in relevant SKILL.md files
4. Check `requirements.txt` for any CVE-requiring updates before releasing

---

## Hooks

Two Claude Code hooks are provided:

### `hooks/pre-commit-seo-check.sh`

- Runs on every `Bash` tool invocation when there are staged HTML files
- Blocks commit (exit 2) on critical errors: placeholder text in schema, deprecated schema types
- Warns on (exit 0): title tag length, images without alt text, FID references, meta description length
- Configure in `~/.claude/settings.json` under `hooks.PreToolUse`

### `hooks/validate-schema.py`

- Runs post-edit to validate Schema.org JSON-LD in HTML files
- Configure in `~/.claude/settings.json` under `hooks.PostToolUse` with matcher `Edit|Write`

---

## Key SEO Rules — Must Follow

These rules are enforced throughout the skill and must be preserved in any edits:

### Core Web Vitals

| Metric | Good | Needs Improvement | Poor |
|--------|------|-------------------|------|
| LCP | ≤2.5s | 2.5–4.0s | >4.0s |
| INP | ≤200ms | 200–500ms | >500ms |
| CLS | ≤0.1 | 0.1–0.25 | >0.25 |

- **INP replaced FID on March 12, 2024.** FID was fully removed September 9, 2024.
- **Never reference FID** in any output, recommendation, or documentation.
- Field data (CrUX 75th percentile) is used for ranking — lab data is for debugging only.

### Schema Deprecations

- **HowTo schema**: Deprecated September 2023 — never recommend
- **FAQ schema**: Restricted to government and healthcare sites only (August 2023)
- **SpecialAnnouncement**: Deprecated July 31, 2025 — never recommend
- **ClaimReview, VehicleListing**: Deprecated June 2025
- Preferred format: JSON-LD (over Microdata or RDFa)
- Use `WebApplication` for browser-based SaaS, `SoftwareApplication` for native apps

### Quality Gates (Hard Limits)

- ⚠️ **WARNING** at 30+ location pages — enforce 60%+ unique content per page
- 🛑 **HARD STOP** at 50+ location pages — require explicit user justification before proceeding
- ⚠️ **WARNING** at 100+ programmatic pages
- 🛑 **HARD STOP** at 500+ programmatic pages without a prior audit

### E-E-A-T (as of December 2025 Core Update)

E-E-A-T now applies to **all competitive queries**, not just YMYL (Your Money, Your Life). Evaluate:
- **Experience**: First-hand knowledge signals
- **Expertise**: Author credentials and content depth
- **Authoritativeness**: Industry recognition and entity presence
- **Trustworthiness**: Contact info, HTTPS, transparency

### GEO / AI Search (as of 2026)

- Brand mentions correlate 3× more strongly with AI visibility than backlinks
- AI crawlers do not execute JavaScript — server-side rendering is critical
- Optimal passage length for AI citation: 134–167 words
- `llms.txt` standard at domain root for AI crawler guidance
- Allow GPTBot, ClaudeBot, PerplexityBot in `robots.txt` for AI search visibility

---

## SEO Health Score Weights

The aggregate score used in audit reports:

| Category | Weight |
|----------|--------|
| Technical SEO | 25% |
| Content Quality | 25% |
| On-Page SEO | 20% |
| Schema / Structured Data | 10% |
| Performance (CWV) | 10% |
| Images | 5% |
| AI Search Readiness | 5% |

---

## Industry Detection Logic

The orchestrator auto-detects business type from homepage signals:

| Type | Signals |
|------|---------|
| **SaaS** | pricing page, `/features`, `/integrations`, `/docs`, "free trial", "sign up" |
| **Local Service** | phone number, address, service area, "serving [city]", Google Maps embed |
| **E-commerce** | `/products`, `/collections`, `/cart`, "add to cart", product schema |
| **Publisher** | `/blog`, `/articles`, article schema, author pages, publication dates |
| **Agency** | `/case-studies`, `/portfolio`, client logos, "our work" |

---

## Installation Targets

The installer (`install.sh` / `install.ps1`) copies files to:

| Component | Installed Path |
|-----------|---------------|
| Main skill | `~/.claude/skills/seo/` |
| Sub-skills | `~/.claude/skills/seo-*/` |
| Subagents | `~/.claude/agents/seo-*.md` |
| Scripts | `~/.claude/skills/seo/scripts/` |
| Hooks | `~/.claude/skills/seo/hooks/` |
| Schema templates | `~/.claude/skills/seo/schema/` |
| Reference PDFs | `~/.claude/skills/seo/pdf/` |

Claude Code CLI command is `claude` (not `claude-code`).

---

## MCP Integrations

The skill integrates with external SEO data via MCP servers. See `docs/MCP-INTEGRATION.md` for full setup. Key integrations:

| Tool | Package | Type |
|------|---------|------|
| Ahrefs | `@ahrefs/mcp` | Official |
| Semrush | `https://mcp.semrush.com/v1/mcp` | Official (remote) |
| Google Search Console | `mcp-server-gsc` | Community |
| PageSpeed Insights | `mcp-server-pagespeed` | Community |
| DataForSEO | `dataforseo-mcp-server` | Community |

When MCP tools are available, prefer them over static HTML analysis for CWV and backlink data. When unavailable, skills degrade gracefully to HTML-source-based analysis.

---

## Output Files

Skills generate output files in the working directory (gitignored):

| File | Produced by |
|------|-------------|
| `FULL-AUDIT-REPORT.md` | `/seo audit` |
| `ACTION-PLAN.md` | `/seo audit` |
| `GEO-ANALYSIS.md` | `/seo geo` |
| `screenshots/` | Visual subagent (Playwright) |

These are excluded from version control via `.gitignore`.

---

## Common Mistakes to Avoid

- Do not reference **FID** anywhere — it is retired; use **INP**
- Do not recommend **HowTo** or **SpecialAnnouncement** schema — they are deprecated
- Do not use FAQ schema for commercial/SaaS sites — restricted to gov/healthcare only
- Do not pre-load all reference files — load on-demand only
- Do not use `"tools"` as a YAML list in agent frontmatter — use a comma-separated string
- Do not exceed the main `seo/SKILL.md` target of ~200 lines — keep it concise and delegate to sub-skills
- Do not push audit report files (`*-AUDIT-REPORT.md`, `*-ACTION-PLAN.md`) to git

---

## Deferred Work (TODO.md)

Active backlog items as of February 2026:

- Fake freshness detection (compare visible dates vs actual content changes)
- Mobile content parity check (meta tags, structured data, content completeness)
- Google Discover optimization checks (clickbait detection, content depth, Feb 2026 update)
- Brand mention analysis Python implementation (currently skill-only, no programmatic scoring)
