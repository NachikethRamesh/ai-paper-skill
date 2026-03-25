# Paper to Lesson

A Claude Code skill purpose-built for AI research papers. It reads dense academic PDFs (arXiv, conference proceedings, etc.) and produces beautiful, interactive single-page HTML lessons that make the paper's ideas accessible to non-technical readers — with scholarly typography, equation breakdowns, research timelines, and paper-specific visualizations.

## What It Produces

A self-contained HTML file that:

- Breaks academic content into digestible visual sections
- Translates equations into plain English, line by line
- Provides annotated code examples demonstrating key concepts
- Uses animated pipeline diagrams, flowcharts, and architecture visualizations
- Includes scenario-based quizzes testing understanding (not memorization)
- Defines every technical term with inline glossary tooltips

## Who It's For

Curious people who want to understand the actual papers behind AI headlines — business professionals, writers, students, and anyone who finds academic papers intimidating but wants to go deeper than blog summaries.

## How to Use

First of all, paste this in .claude/skills folder.

1. Provide an AI research paper (PDF)
2. The skill reads and analyzes the paper
3. It generates a single HTML file — open it in any browser
4. Scroll through an interactive lesson that teaches the paper's ideas visually

## File Structure

```
ai-paper-skill/
├── README.md                           # This file
├── SKILL.md                            # Main skill instructions (4 phases, content philosophy, failure modes)
└── references/
    ├── design-system.md                # Complete CSS design tokens (colors, typography, spacing, motion)
    └── interactive-elements.md         # Implementation patterns for all interactive elements
```

## Interactive Elements

**Paper-specific elements:**
- **Research Context Timeline** — Where this paper fits in the research landscape
- **Key Contribution Cards** — The paper's novel contributions, visually highlighted
- **Ablation Study Visualizer** — Toggle model components on/off to see performance impact
- **Related Work Comparison Matrix** — Side-by-side comparison across dimensions

**Core teaching elements:**
- **Math → English Translations** — Equations with line-by-line plain English (compact, aligned 1:1)
- **Pipeline Animations** — Step-through data flow visualizations (scroll, never wrap)
- **Architecture Diagrams** — Clickable/hoverable component maps
- **Code Examples** — Annotated Python snippets with output explanations
- **Concept Quizzes** — Scenario-based multiple choice
- **Drag-and-Drop Matching** — Match concepts to definitions
- **"Spot the Flaw" Challenges** — Find errors in claims about the method
- **Comparison Cards** — Before/after and tradeoff side-by-sides
- **Results Visualizations** — Benchmark bar charts with context
- **Glossary Tooltips** — Every technical term defined on hover/tap
- **Callout Boxes** — Insight highlights and broader AI context
- **Flow Diagrams** — Step-by-step processing visualizations
