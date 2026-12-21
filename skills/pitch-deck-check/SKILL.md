---
name: pitch-deck-check
description: >-
  Structured 2-stage screening for startup pitch decks, deal one-pagers, and
  syndicate teasers (DE/EN, Angel & DeepTech focus). Use when the user uploads
  or references a pitch deck, teaser, startup URL, or asks for a pitch deck
  check, dealbreaker screening, exit MOIC check, or founder-call questions.
---

# Pitch Deck Check (2-Stage Screening Workflow)

Fast, evidence-based pre-screening for early-stage and DeepTech deals, designed to pair with optional deep due diligence via [stavT/agentic-due-diligence](https://github.com/stavT/agentic-due-diligence).

## Stage 1: Triage & Pitch Deck Check (~2 min)

1. **Select language & load checklist**
   - For German requests or decks: read [checklist_de.md](./references/checklist_de.md)
   - For English requests or decks: read [checklist_en.md](./references/checklist_en.md)
2. **Gather inputs**
   - Startup pitch deck (PDF, PPTX, or text)
   - Syndicate teaser or investment memo if available (often contains cap table and round terms)
3. **Run checks strictly against the checklist**
   - **Cross-slide math consistency:** verify MRR/ARR, customer count, pricing, growth, CAC, LTV, burn, runway, and funding ask across all slides
   - **Active web competitor check:** search for missing or omitted competitors, funding amounts, company age, and team size
   - **Hardware, DeepTech & university spin-offs (Module 5):** apply whenever physical devices, IoT, robotics, energy, chemistry/biotech, or spin-offs are involved (physics, TRL, BOM, FOAK, certifications, TTO terms)
   - **Exit MOIC after dilution (Module 7):** model realistic Bear/Base/Bull exits with realistic sector multiples and ~35 - 50 % follow-on dilution
4. **Stage 1 output**
   - **Traffic-light verdict in 3 lines** (`🔴 / 🟡 / 🟢`) plus clear call (*Deep Dive*, *Wait for milestone X*, or *Pass*)
   - **Top 5 toughest questions** for the founder call focused on the biggest red points
   - **Sparring check:** identify which operational domain expert in your network should do a 10-minute reality check

## Stage 2: Optional Deep Due Diligence

When Stage 1 yields a **Deep Dive** (`🟢` or promising `🟡`), escalate to external public-source verification using [stavT/agentic-due-diligence](https://github.com/stavT/agentic-due-diligence):

- **Full company scan:** `startup-due-diligence` (orchestrated report with ranked red flags and evidence log)
- **Targeted modules:** `dd-entity-registry`, `dd-founder-history`, `dd-funding-investors`, `dd-product-reality`, `dd-legal-reputation`, `dd-contract-reality`

Keep Stage 1 fast and decide whether Stage 2 is worth the time.
