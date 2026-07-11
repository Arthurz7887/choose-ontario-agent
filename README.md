# Choose an Ontario Real Estate Agent — Claude Skill

A **vendor-neutral** Claude skill that helps Ontario consumers — **home buyers,
sellers, tenants, and landlords** — evaluate, interview, and verify a residential
real estate agent. It teaches you *how to judge* an agent (it never recommends a
specific one), explains the rules that protect you under **TRESA**, **RECO**, and
(for rentals) the **RTA**, and can run an online background check on an agent you're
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
| **Red-Flag Review** | Describe an interaction; get the TRESA / RECO / RTA provisions it may implicate and next steps |

**Four audiences, four question sets:** separate evaluation criteria and interview
scripts for a **buyer's agent**, a **listing (seller's) agent**, a **tenant's agent**
(yes, tenants can have one — the landlord usually pays), and a **landlord's leasing
agent**. Commercial clients get an honest routing note: RECO verification transfers,
but the residential criteria don't — and the skill says so instead of mis-serving them.

**Beyond checklists — capability tests.** Every agent has rehearsed interview answers.
The skill includes answer keys for scenario questions (multiple offers, low appraisal,
failed conditions), a walk-through-your-CMA test, public sold-data spot checks, and a
referral-fee integrity test — so you grade competence, not confidence.

**Consumer-protection facts most guides skip:** the mandatory RECO Information Guide,
the required disclosure of how many competing offers exist, holdover-clause commission
traps, deposit trust-account rules and RECO deposit insurance, why there's NO
cooling-off on resale (but 10 days on new condos), illegal rental deposits, rental
scam defence, and tenant-screening rules under the Human Rights Code.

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
- "Do I need a realtor to rent an apartment in Toronto? Who pays them?"
- "I'm renting out my condo — how do I pick a leasing agent?"
- "Research this agent for me: Jane Smith, XYZ Realty, Mississauga."
- "My agent wants me to waive the inspection on every offer — is that normal?"
- "The landlord's agent is asking for a damage deposit — is that legal?"
- "怎么选地产经纪？" (responds in your language; official terms stay in English with glosses)

---

## Design principles

- **Vendor-neutral** — no named recommendations, ever. It even tells sellers when the
  no-agent path (private sale with a lawyer, or mere posting) is worth considering.
- **Evidence over opinion** — every claim about an agent must be verifiable from a
  public source, with the source cited; capability tests over self-reported claims.
- **Four perspectives, four criteria sets** — buyer ≠ seller ≠ tenant ≠ landlord.
- **Consumer protection first** — it surfaces red flags, pressure tactics, illegal
  practices, and when (and how) to report to RECO — including what RECO cannot do.
- **Honest about limits** — unverified is labeled unverified; it never states a
  verification result it didn't actually retrieve.

---

## Scope & limitations

- **Ontario only.** Other provinces have different regulators and legislation. The skill
  declines out-of-province questions rather than guessing.
- **Residential only.** Commercial clients get a short honest routing section (RECO
  verification transfers; the evaluation criteria don't), not full guidance.
- **Not legal, mortgage, or tax advice.** It refers you to the right licensed
  professional — and LTB dispute strategy is out of scope.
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
- [LTB — Residential Tenancies Act guides](https://tribunalsontario.ca/ltb/)
- [Ontario — Residential rent increases & Standard Lease](https://www.ontario.ca/page/rental-housing)
- [OHRC — Human Rights and rental housing (O. Reg. 290/98)](https://www.ohrc.on.ca/)
- [Tarion](https://www.tarion.com/) / [HCRA Ontario Builder Directory](https://obd.hcraontario.ca/)
- [FINTRAC — real estate sector obligations](https://fintrac-canafe.canada.ca/)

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
