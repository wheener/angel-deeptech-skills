# Angel & DeepTech Skills

Open-source **Agent Skills** (`SKILL.md` standard) for fast, structured early-stage and DeepTech investment screening in **English and German**.

Works with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **GitHub Copilot**, and as standalone checklists in **Claude**, **Gemini**, or **ChatGPT**.

---

## End-to-End Screening Workflow

1. **Stage 1 - Triage (`pitch-deck-check`, ~2 min):** Cross-checks slide math, searches omitted competitors, applies DeepTech/Hardware/TTO checks, and models dilution-adjusted Exit MOIC
2. **Stage 2 - Founder Call (`founder-call-debrief`):** Mode A turns open red flags into a 1-page pre-call briefing; Mode B evaluates call transcripts against every open point
3. **Stage 3 - Terms & Structure (`term-sheet-cla-check` / `spv-syndicate-check`):** Flags dealbreaker clauses, cap-table/dead-equity risks, fee stacks, carry hurdles, and DACH GmbH holding points
4. **Optional Deep Due Diligence:** Escalate promising deals to [stavT/agentic-due-diligence](https://github.com/stavT/agentic-due-diligence) for registry, founder history, funding filings, product reality, and legal verification

---

## Included Skills

| Skill | Focus | References |
| :--- | :--- | :--- |
| [`pitch-deck-check`](./skills/pitch-deck-check/SKILL.md) | 2-stage screening for pitch decks, one-pagers & syndicate teasers | [DE](./skills/pitch-deck-check/references/checklist_de.md) / [EN](./skills/pitch-deck-check/references/checklist_en.md) |
| [`term-sheet-cla-check`](./skills/term-sheet-cla-check/SKILL.md) | Term sheets, CLAs, SAFEs, cap tables, dead equity & liquidation preferences | [DE](./skills/term-sheet-cla-check/references/checklist_de.md) / [EN](./skills/term-sheet-cla-check/references/checklist_en.md) |
| [`founder-call-debrief`](./skills/founder-call-debrief/SKILL.md) | Pre-call 1-page briefing & post-call transcript cross-check | [DE](./skills/founder-call-debrief/references/template_de.md) / [EN](./skills/founder-call-debrief/references/template_en.md) |
| [`spv-syndicate-check`](./skills/spv-syndicate-check/SKILL.md) | SPVs, syndicates, fee stack/VAT, carry hurdle, ring-fencing & holding fit | [DE](./skills/spv-syndicate-check/references/checklist_de.md) / [EN](./skills/spv-syndicate-check/references/checklist_en.md) |

---

## How to Use

### Antigravity / Claude Code / Cursor / Codex
Copy the desired folders from `skills/` into your skills directory:
- **Global (Antigravity):** `~/.gemini/config/skills/<skill-name>`
- **Global (Claude Code):** `~/.claude/skills/<skill-name>`
- **Project-level:** `.agents/skills/<skill-name>`

### Web Chat (Gemini / Claude / ChatGPT with Web Search)
Upload the matching Markdown checklist or template from `skills/<skill-name>/references/` together with your PDF/transcript/term sheet and ask the model to apply it strictly.

### Remote Agents
Fetch any skill directly from GitHub:
- `https://raw.githubusercontent.com/wheener/angel-deeptech-skills/main/skills/pitch-deck-check/SKILL.md`
- `https://raw.githubusercontent.com/wheener/angel-deeptech-skills/main/skills/term-sheet-cla-check/SKILL.md`
- `https://raw.githubusercontent.com/wheener/angel-deeptech-skills/main/skills/founder-call-debrief/SKILL.md`
- `https://raw.githubusercontent.com/wheener/angel-deeptech-skills/main/skills/spv-syndicate-check/SKILL.md`

---

## Sources & Credits

Checklists draw on early-stage angel and DeepTech frameworks from Arnas Braeutigam (*So geht Angel Fundraising*, Ch. 7), Pjotr van Schothorst (*PVS Investments*), Sequoia, Y Combinator, and Point Nine.

## License

MIT License - see [LICENSE](./LICENSE).
