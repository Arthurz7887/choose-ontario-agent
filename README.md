# Choose an Ontario Real Estate Agent — Claude Skill

A **vendor-neutral** Claude skill that helps Ontario consumers — **buyers and sellers** —
evaluate, interview, and verify a real estate agent. It teaches you *how to judge* an
agent (it never recommends a specific one), explains the rules that protect you under
**TRESA** and **RECO**, and can run an online background check on an agent you're
considering.

> ⚖️ Educational only — **not legal advice**, and **not an endorsement of any agent or
> brokerage**. Ontario-specific. See [Disclaimer](#disclaimer).

---

## Why this exists

Most "how to choose a realtor" advice online is written *by* agents to win your
business. This skill flips that: it takes the consumer's side, grounds every claim in
Ontario regulation, and insists on evidence you can verify yourself. If you ask it
"is Agent X any good?", it won't give you a verdict — it will hand you the tools to
reach your own.

---

## What it does

| Mode | You get |
|------|---------|
| **Interactive Evaluation** | A guided Q&A that turns your situation into a personalized checklist |
| **Interview Script / Checklist** | Ready-to-use questions (separate buyer and seller sets), optional scoring rubric |
| **Agent Research Report** | An online background check → neutral dossier with sources and gaps flagged |
| **Comparison Matrix** | 2+ candidates scored side-by-side on the same criteria |
| **Red-Flag Review** | Describe an interaction; get the TRESA / RECO provisions it may implicate and next steps |

**Covers both sides of the deal:** separate evaluation criteria and interview scripts
for a **buyer's agent** and a **listing (seller's) agent**.

---

## Online research workflow

Give it an agent's name (plus brokerage/city if you have them) and it works through:

1. **RECO Registrant Search** — registration status, level, current brokerage, and any
   enforcement activity in the past five years (`registrantsearch.reco.on.ca`)
2. **Brokerage website** — confirm they're currently listed there
3. **Review platforms** — Google, RankMyAgent, Zillow, Reddit — summarizing *patterns*,
   not star averages
4. **Transaction evidence** — public listings/solds (HouseSigma, Realtor.ca, Zolo)
5. **Professional footprint** — LinkedIn + designation verification against issuing bodies
6. **News / court / regulatory** — Google News, CanLII
7. **Output** — a structured dossier that explicitly flags what could *not* be verified

If the environment has no web tools, it drops into **guide mode**: it tells you exactly
what to search and helps you interpret what you find. It never fabricates a verification.

---

## Install

Claude skills live in a `SKILL.md` inside a folder that matches the skill's name.

**Personal (all your projects):**
```bash
git clone https://github.com/Arthurz7887/choose-ontario-agent.git
cp -r choose-ontario-agent ~/.claude/skills/choose-ontario-agent
```

**Single project:**
```bash
cp -r choose-ontario-agent /path/to/your/project/.claude/skills/choose-ontario-agent
```

The folder must be named `choose-ontario-agent` (matching the `name:` in the frontmatter).
Works in Claude Code (CLI, desktop, IDE) and any harness that loads Claude skills.

---

## Use it

Just talk naturally — the skill triggers on intent, not a magic command:

- "How do I choose a buyer's agent in the GTA?"
- "I'm selling a condo in Ottawa — what should I ask listing agents?"
- "Research this agent for me: Jane Smith, XYZ Realty, Mississauga."
- "Compare these two agents for me."
- "My agent wants me to waive the inspection on every offer — is that normal?"
- "Explain the BRA — do I have to sign one just to see houses?"

---

## Design principles

- **Vendor-neutral** — no named recommendations, ever.
- **Evidence over opinion** — every claim about an agent must be verifiable from a
  public source, with the source cited.
- **Buyer ≠ seller** — the two sides are evaluated on different criteria.
- **Consumer protection first** — it surfaces red flags, pressure tactics, and when to
  report to RECO.
- **Honest about limits** — unverified is labeled unverified; it won't guess.

---

## Scope & limitations

- **Ontario only.** Other provinces have different regulators and legislation. The skill
  declines out-of-province questions rather than guessing.
- **Not legal, mortgage, or tax advice.** It refers you to the right licensed
  professional.
- **Regulations change.** The embedded TRESA/RECO summary carries a *staleness guard*
  and a last-reviewed date; for consequential decisions it will re-verify against a live
  official source before relying on a specific rule.

---

## Accuracy & sources

The regulatory content was verified against primary and official sources
(**knowledge last reviewed: 2026-07**):

- [RECO — TRESA explained](https://www.reco.on.ca/agents-and-brokerages/tresa-explained)
- [RECO — Make sure your agent is registered](https://www.reco.on.ca/consumers/make-sure-your-real-estate-agent-is-registered)
- [RECO Registrant Search](https://registrantsearch.reco.on.ca/)
- [OREA — TRESA](https://www.orea.com/tresa)

If you spot an outdated rule or a broken link, please open an issue (see below).

---

## Contributing

Issues and PRs welcome — especially:

- Regulatory updates when TRESA/RECO rules change
- New red flags or interview questions from real experience
- Corrections to any factual claim (cite an official source)

Keep the skill **vendor-neutral**: contributions that promote a specific agent,
brokerage, or team will be declined.

---

## Disclaimer

This skill produces **educational information only**. It is **not legal advice** and
does **not endorse** any specific agent or brokerage. Real estate regulation changes;
verify all regulatory information at [reco.on.ca](https://www.reco.on.ca) and consult a
licensed Ontario real estate lawyer for legal questions.

---

## License

[MIT](LICENSE) — permissive; anyone can use, modify, and redistribute with attribution.
© 2026 Arthur Zhao.
