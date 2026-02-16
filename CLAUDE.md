# CLAUDE.md — Claude SEO

## Project Overview

**Claude SEO** is a comprehensive SEO analysis skill for Claude Code. It provides a modular, multi-skill architecture with 12 specialized sub-skills and 6 subagents that perform technical SEO audits, content quality analysis (E-E-A-T), schema markup validation, image optimization, sitemap analysis, AI search optimization (GEO), and strategic planning.

This is **not** a traditional application — it is a Claude Code skill set installed to `~/.claude/skills/` and `~/.claude/agents/`. The repository contains the source files, installer scripts, and documentation.

**Repository:** `github.com/AgriciDaniel/claude-seo`
**License:** MIT

## Repository Structure

```
SEO-Audit/
├── seo/                        # Main orchestrator skill
│   ├── SKILL.md                    # Entry point — routes /seo commands
│   └── references/                 # On-demand reference data
│       ├── cwv-thresholds.md           # Core Web Vitals thresholds
│       ├── schema-types.md             # Schema.org types + deprecation status
│       ├── eeat-framework.md           # E-E-A-T evaluation criteria
│       └── quality-gates.md            # Content length/uniqueness thresholds
│
├── skills/                     # 12 sub-skills (each has SKILL.md)
│   ├── seo-audit/                  # Full site audit with parallel subagents
│   ├── seo-page/                   # Deep single-page analysis
│   ├── seo-technical/              # Technical SEO (8 categories)
│   ├── seo-content/                # E-E-A-T and content quality
│   ├── seo-schema/                 # Schema detection/validation/generation
│   ├── seo-images/                 # Image optimization
│   ├── seo-sitemap/                # Sitemap analysis and generation
│   ├── seo-geo/                    # AI Overviews / GEO optimization
│   ├── seo-plan/                   # Strategic SEO planning
│   │   └── assets/                     # Industry templates (saas, ecommerce, etc.)
│   ├── seo-programmatic/           # Programmatic SEO at scale
│   ├── seo-competitor-pages/       # "X vs Y" comparison pages
│   └── seo-hreflang/              # Hreflang/i18n SEO
│
├── agents/                     # 6 subagents for parallel audit delegation
│   ├── seo-technical.md
│   ├── seo-content.md
│   ├── seo-schema.md
│   ├── seo-sitemap.md
│   ├── seo-performance.md
│   └── seo-visual.md
│
├── scripts/                    # Python utilities
│   ├── fetch_page.py               # HTTP fetcher with redirect tracking
│   ├── parse_html.py               # HTML parser extracting SEO elements
│   ├── capture_screenshot.py       # Playwright-based screenshots
│   └── analyze_visual.py           # Visual analysis helper
│
├── hooks/                      # Claude Code automation hooks
│   ├── validate-schema.py          # PostToolUse: validates JSON-LD on Edit/Write
│   └── pre-commit-seo-check.sh     # PreToolUse: SEO checks on staged HTML files
│
├── schema/
│   └── templates.json              # Ready-to-use JSON-LD templates
│
├── pdf/
│   └── google-seo-reference.md     # Google SEO quick-reference guide
│
├── docs/                       # Documentation
│   ├── ARCHITECTURE.md
│   ├── COMMANDS.md
│   ├── INSTALLATION.md
│   ├── MCP-INTEGRATION.md
│   └── TROUBLESHOOTING.md
│
├── install.sh                  # Unix/macOS/Linux installer
├── install.ps1                 # Windows PowerShell installer
├── uninstall.sh                # Uninstaller
├── requirements.txt            # Python dependencies (version-pinned with CVE awareness)
├── README.md
├── CHANGELOG.md
├── TODO.md
└── LICENSE
```

## Key Architecture Concepts

### Skill System

Each skill is a Markdown file with YAML frontmatter (`SKILL.md`):
```yaml
---
name: skill-name
description: >
  Activation keywords and use cases (up to 1024 chars).
allowed-tools:
  - Read
  - Bash
  - WebFetch
---
# Instructions...
```

The main `seo/SKILL.md` acts as the orchestrator, routing `/seo <subcommand>` to the correct sub-skill.

### Subagent System

Subagents are Markdown files in `agents/` with frontmatter:
```yaml
---
name: seo-technical
description: What this agent does.
tools: Read, Bash, Write, Glob, Grep
---
# Agent instructions...
```

During `/seo audit`, the orchestrator spawns 6 subagents **in parallel** to analyze different aspects, then aggregates results into a unified report.

### Reference Files

Static data files in `seo/references/` loaded **on-demand** (not at startup) to avoid bloating context. Always load only what's needed for the current analysis.

## Commands

| Command | Description |
|---------|-------------|
| `/seo audit <url>` | Full site audit with parallel subagent delegation |
| `/seo page <url>` | Deep single-page analysis |
| `/seo technical <url>` | Technical SEO audit (8 categories) |
| `/seo content <url>` | E-E-A-T and content quality analysis |
| `/seo schema <url>` | Schema detection, validation, generation |
| `/seo images <url>` | Image optimization analysis |
| `/seo sitemap <url>` | Analyze existing XML sitemap |
| `/seo sitemap generate` | Generate new sitemap from templates |
| `/seo geo <url>` | AI Overviews / GEO optimization |
| `/seo plan <type>` | Strategic planning (saas, local, ecommerce, publisher, agency) |
| `/seo programmatic [url\|plan]` | Programmatic SEO analysis |
| `/seo competitor-pages [url\|generate]` | Competitor comparison pages |
| `/seo hreflang [url]` | Hreflang/i18n audit and generation |

## Development Conventions

### File Naming

| Type | Pattern | Example |
|------|---------|---------|
| Skill | `seo-{name}/SKILL.md` | `seo-audit/SKILL.md` |
| Agent | `seo-{name}.md` | `seo-technical.md` |
| Reference | `{topic}.md` | `cwv-thresholds.md` |
| Script | `{action}_{target}.py` | `fetch_page.py` |
| Template | `{industry}.md` | `saas.md` |

### Python Scripts

- Target Python 3.8+ compatibility
- Use type hints (`typing` module)
- Graceful import failures with helpful error messages:
  ```python
  try:
      import requests
  except ImportError:
      print("Error: requests library required. Install with: pip install requests")
      sys.exit(1)
  ```
- Scripts are both importable (function API) and CLI-runnable (`if __name__ == "__main__"`)
- Use `argparse` for CLI argument parsing

### Dependencies

Defined in `requirements.txt` with **bounded version pinning** and CVE-aware minimums:
- `beautifulsoup4>=4.12.0,<5.0.0` — HTML parsing
- `requests>=2.32.4,<3.0.0` — HTTP client
- `lxml>=6.0.2,<7.0.0` — XML/HTML parser backend
- `playwright>=1.56.0,<2.0.0` — Screenshot capture (optional)
- `Pillow>=12.1.0,<13.0.0` — Image analysis
- `urllib3>=2.6.3,<3.0.0` — HTTP library
- `validators>=0.22.0,<1.0.0` — URL validation

When updating dependencies, always check for CVEs and document the reason for minimum version bumps.

## Critical SEO Rules (Must Follow)

These are hard constraints enforced throughout the codebase:

### Core Web Vitals
- **INP** (Interaction to Next Paint) is the sole interactivity metric. **Never reference FID** — it was removed September 9, 2024
- Thresholds: LCP < 2.5s, INP < 200ms, CLS < 0.1

### Schema Markup
- **Never recommend HowTo schema** — deprecated September 2023
- **FAQ schema restricted** to government and healthcare sites only (August 2023)
- **SpecialAnnouncement** — deprecated July 31, 2025
- **ClaimReview, VehicleListing** — retired June 2025
- Prefer JSON-LD format over Microdata or RDFa
- Always use `@context: "https://schema.org"`

### Quality Gates
- WARNING at 30+ location pages (enforce 60%+ unique content)
- HARD STOP at 50+ location pages (require user justification)
- Programmatic SEO: WARNING at 100+ pages, HARD STOP at 500+ without audit
- Thin content detection enforced per page type (see `references/quality-gates.md`)

### E-E-A-T Framework
- Updated for December 2025 core update — now applies to **all competitive queries**, not just YMYL
- Evaluate: Experience, Expertise, Authoritativeness, Trustworthiness

## Hooks

### Post-Edit Schema Validation (`hooks/validate-schema.py`)
- Triggered on `Edit` and `Write` tool uses
- Validates JSON-LD in HTML files (.html, .htm, .jsx, .tsx, .vue, .svelte, .php, .ejs)
- **Blocks** (exit code 2) on: placeholder text, deprecated schema types
- **Warns** (exit code 1) on: missing @context/@type, invalid @context

### Pre-Commit SEO Check (`hooks/pre-commit-seo-check.sh`)
- Triggered on `Bash` tool uses (checks if staged files exist first)
- Checks staged HTML files for: placeholder text in schema, title length (30-70 chars), missing alt text, deprecated schema types, FID references, meta description length (120-160 chars)
- **Blocks** (exit code 2) on critical errors

## Adding New Components

### New Sub-Skill
1. Create `skills/seo-newskill/SKILL.md` with YAML frontmatter (name, description)
2. Write skill instructions in Markdown
3. Update `seo/SKILL.md` routing table to include the new command
4. Update `docs/COMMANDS.md` and `README.md`

### New Subagent
1. Create `agents/seo-newagent.md` with YAML frontmatter (name, description, tools)
2. Write agent instructions
3. Reference from relevant skills (e.g., add to audit delegation list)

### New Reference File
1. Create in `seo/references/` directory
2. Reference in relevant skill(s) with load-on-demand pattern

### New Schema Template
1. Add to `schema/templates.json` following the existing structure
2. Include: type, description, and complete JSON-LD template with placeholder values

## MCP Integrations

The skill can integrate with external SEO data via MCP servers:
- **Ahrefs** (`@ahrefs/mcp`) — Official, backlinks/keywords/audit
- **Semrush** (`https://mcp.semrush.com/v1/mcp`) — Official remote endpoint
- **Google Search Console** (`mcp-server-gsc`) — Community
- **PageSpeed Insights** (`mcp-server-pagespeed`) — Community
- **DataForSEO** (`dataforseo-mcp-server`) — Community

See `docs/MCP-INTEGRATION.md` for configuration details.

## Installation

The installer (`install.sh` / `install.ps1`) copies files to `~/.claude/`:
- Skills to `~/.claude/skills/seo/` and `~/.claude/skills/seo-*/`
- Agents to `~/.claude/agents/seo-*.md`
- Scripts, hooks, schema templates, and reference docs into the skill directory

It also installs Python dependencies and optionally Playwright for screenshots.

## Current TODO Items

See `TODO.md` for deferred work:
- Fake freshness detection (compare dates vs actual content changes)
- Mobile content parity check (mobile vs desktop equivalence)
- Discover optimization checks (clickbait detection, content depth)
- Brand mention analysis Python implementation
