# Angel & DeepTech Skills

Open-source **Agent Skills** (`SKILL.md` standard) for fast, structured early-stage and DeepTech investment screening in **English and German**.

Works with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **GitHub Copilot**, and as standalone checklists in **Claude**, **Gemini**, or **ChatGPT**.

---

## 2-Stage Screening Workflow

1. **Stage 1 - Triage (`pitch-deck-check`, ~2 min):**
   - Cross-checks all numbers across every slide for internal consistency
   - Runs an active web check for omitted competitors
   - Applies DeepTech / Hardware / Uni spin-off checks (physics, TRL, BOM, FOAK, certifications, TTO terms)
   - Models realistic, dilution-adjusted Exit MOIC (Bear / Base / Bull)
   - Outputs a traffic-light verdict (`🔴 / 🟡 / 🟢`), the 5 toughest founder-call questions, and a sparring check
2. **Stage 2 - Deep Due Diligence (only on Green / Yellow):**
   - Escalate to [stavT/agentic-due-diligence](https://github.com/stavT/agentic-due-diligence) for registry, founder history, funding claims, product reality, and legal verification

---

## Included Skills

| Skill | Focus | References |
| :--- | :--- | :--- |
| [`pitch-deck-check`](./skills/pitch-deck-check/SKILL.md) | 2-stage screening for pitch decks, one-pagers & syndicate teasers | [DE](./skills/pitch-deck-check/references/checklist_de.md) / [EN](./skills/pitch-deck-check/references/checklist_en.md) |

---

## How to Use

### Antigravity / Claude Code / Cursor / Codex
Copy `skills/pitch-deck-check` into your skills directory:
- **Global (Antigravity):** `~/.gemini/config/skills/pitch-deck-check`
- **Global (Claude Code):** `~/.claude/skills/pitch-deck-check`
- **Project-level:** `.agents/skills/pitch-deck-check`

### Web Chat (Gemini / Claude / ChatGPT with Web Search)
Upload either [`checklist_en.md`](./skills/pitch-deck-check/references/checklist_en.md) or [`checklist_de.md`](./skills/pitch-deck-check/references/checklist_de.md) together with the startup pitch deck PDF (and syndicate teaser if available), then paste the prompt from Section 0 of the checklist.

### Remote Agents
Fetch the skill directly from GitHub:
- `https://raw.githubusercontent.com/wheener/angel-deeptech-skills/main/skills/pitch-deck-check/SKILL.md`
- `https://raw.githubusercontent.com/wheener/angel-deeptech-skills/main/skills/pitch-deck-check/references/checklist_en.md`
- `https://raw.githubusercontent.com/wheener/angel-deeptech-skills/main/skills/pitch-deck-check/references/checklist_de.md`

---

## Roadmap

- `term-sheet-cla-check` - Cap table, CLA/SAFE, valuation cap, discount, dead equity, liquidation preference
- `founder-call-debrief` - Pre-call briefing from red points plus transcript cross-check
- `spv-syndicate-check` - Setup fees, carry, hurdle rate, ring-fencing, vehicle tax structure

---

## Sources & Credits

Checklists draw on early-stage angel and DeepTech frameworks from Arnas Braeutigam (*So geht Angel Fundraising*, Ch. 7), Pjotr van Schothorst (*PVS Investments*), Sequoia, Y Combinator, and Point Nine.

## License

MIT License - see [LICENSE](./LICENSE).
