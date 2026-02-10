# CLAUDE.md — Marketing Skills for Claude Code

## Project Overview

This is a **marketing knowledge base and skills library** for Claude Code. It provides AI agents with specialized, prompt-based instructions for solving specific marketing challenges. There is no application code, no build system, and no runtime dependencies — the entire project is structured markdown consumed by Claude Code.

**Author:** Corey Haines (https://corey.co)
**License:** MIT

## Repository Structure

```
marketingskills/
├── CLAUDE.md                          # This file
├── README.md                          # User-facing documentation and installation guide
├── .claude-plugin/
│   └── marketplace.json               # Plugin manifest for Claude Code plugin system
└── skills/                            # 23 specialized marketing skill modules
    ├── ab-test-setup/SKILL.md         # A/B testing and experiment design
    ├── analytics-tracking/SKILL.md    # GA4, event tracking, measurement
    ├── competitor-alternatives/SKILL.md # Competitor comparison and "vs" pages
    ├── copy-editing/SKILL.md          # Edit and polish existing copy
    ├── copywriting/SKILL.md           # Marketing copy for any page
    ├── email-sequence/SKILL.md        # Email automation and drip campaigns
    ├── form-cro/SKILL.md              # Lead capture and contact form optimization
    ├── free-tool-strategy/SKILL.md    # Engineering-as-marketing tools
    ├── launch-strategy/SKILL.md       # Product launches and feature announcements
    ├── marketing-ideas/SKILL.md       # 140 SaaS marketing strategies
    ├── marketing-psychology/SKILL.md  # 70+ mental models for marketing
    ├── onboarding-cro/SKILL.md        # Post-signup activation and onboarding
    ├── page-cro/SKILL.md              # General page conversion optimization
    ├── paid-ads/SKILL.md              # Google Ads, Meta, LinkedIn campaigns
    ├── paywall-upgrade-cro/SKILL.md   # In-app paywalls and upgrade modals
    ├── popup-cro/SKILL.md             # Popup and modal optimization
    ├── pricing-strategy/SKILL.md      # Pricing research, tiers, packaging
    ├── programmatic-seo/SKILL.md      # SEO at scale with templates
    ├── referral-program/SKILL.md      # Referral and affiliate programs
    ├── schema-markup/SKILL.md         # Structured data and JSON-LD
    ├── seo-audit/SKILL.md             # Technical and on-page SEO audits
    ├── signup-flow-cro/SKILL.md       # Signup and registration flow optimization
    └── social-content/SKILL.md        # LinkedIn, Twitter, TikTok content
```

## Skill Categories

| Category | Skills |
|----------|--------|
| **Conversion Optimization** | page-cro, signup-flow-cro, onboarding-cro, form-cro, popup-cro, paywall-upgrade-cro |
| **Content & Copy** | copywriting, copy-editing, email-sequence, social-content |
| **SEO & Discovery** | seo-audit, programmatic-seo, competitor-alternatives, schema-markup |
| **Paid & Distribution** | paid-ads, social-content |
| **Measurement & Testing** | analytics-tracking, ab-test-setup |
| **Growth Engineering** | free-tool-strategy, referral-program |
| **Strategy & Monetization** | marketing-ideas, marketing-psychology, launch-strategy, pricing-strategy |

## Skill File Format

Every skill lives in `skills/<skill-name>/SKILL.md` and follows this structure:

```markdown
---
name: skill-name
description: Trigger keywords and routing instructions for when to use this skill
---

# Skill Title

[Expert role statement]

## Initial Assessment
[Questions to ask the user before providing recommendations]

## Core Principles / Frameworks
[Methodology and best practices]

## Templates / Checklists
[Actionable templates]

## Experiment Ideas (CRO skills)
[Testable hypotheses and implementations]
```

Key conventions:
- **Frontmatter** uses YAML with `name` and `description` fields
- **`description`** contains trigger keywords/phrases AND cross-references to related skills (e.g., "For email copy, see email-sequence")
- **Expert role statement** opens each skill (e.g., "You are a conversion rate optimization expert")
- **Content is imperative and actionable** — frameworks, checklists, and step-by-step processes, not theory

## Development Conventions

### Adding a New Skill

1. Create a new directory under `skills/` using **kebab-case** (e.g., `skills/new-skill-name/`)
2. Add a single `SKILL.md` file inside that directory
3. Include YAML frontmatter with `name` and `description`
4. Write the `description` to include trigger keywords and cross-references to related skills
5. Register the skill in `.claude-plugin/marketplace.json` under the `skills` array
6. Add the skill to the table in `README.md` under "Available Skills"

### Naming Conventions

- Skill directories: **kebab-case** (e.g., `page-cro`, `ab-test-setup`)
- CRO-related skills use the `-cro` suffix
- Each directory contains exactly one file: `SKILL.md`

### Content Guidelines

- Open with an expert role statement setting the AI's persona
- Start with an "Initial Assessment" section that gathers context from the user
- Provide specific, implementation-ready frameworks — not generic advice
- Include cross-references to related skills where appropriate
- Use numbered lists for sequential processes, bullet lists for options
- Include experiment ideas with testable hypotheses for CRO skills

### Editing Existing Skills

- Preserve the existing structure (frontmatter, headings, sections)
- Keep trigger keywords in `description` accurate and comprehensive
- Maintain cross-references to other skills when adding or changing content
- Do not remove frameworks or sections without replacement

## Technical Details

- **No build system** — no npm, webpack, or compilation step
- **No tests** — quality assurance is through PR review
- **No linting** — markdown formatting follows manual conventions
- **No runtime dependencies** — pure markdown content
- **No environment variables** — no configuration needed

## Installation Methods (for reference)

Skills are consumed by Claude Code through several install paths:
1. **CLI:** `npx add-skill coreyhaines31/marketingskills`
2. **Plugin:** `/plugin install marketing-skills`
3. **Clone:** `cp -r marketingskills/skills/* .claude/skills/`
4. **Submodule:** `git submodule add` into `.claude/marketingskills`
5. **Fork:** Fork and customize directly

## Common Tasks

**Add a skill:** Create `skills/<name>/SKILL.md`, update `marketplace.json` and `README.md`.

**Edit a skill:** Modify the relevant `skills/<name>/SKILL.md` file directly.

**Test a skill:** Install into a Claude Code project and invoke via trigger keywords or `/skill-name`.

**Review cross-references:** When modifying a skill's scope, check `description` fields in related skills to ensure routing is still accurate.
