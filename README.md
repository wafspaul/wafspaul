# Paul Wamocha

**AI Safety & Governance Researcher · Digital Inclusion Practitioner · Program Builder**  
Building at the intersection of AI risk and African development reality — from Nairobi, Kenya.

---

## What I Build

- **AI governance research with real data** — ILO- and World Bank-grounded analysis of how automation reshapes labour markets in Sub-Saharan Africa, with a Senate submission to Parliament of Kenya proposing three amendments to the AI Bill 2026
- **Field-tested education programs** — designed and delivered digital skills training to 6,000+ learners across Kenya and 700 refugees at Dadaab (60% employment rate within three months)
- **Automated intelligence systems** — multi-source AI opportunity pipelines using n8n, Apify, and Notion that monitor the AI governance field, score opportunities against career criteria, and deliver weekly digests
- **Production ML integrations** — first ML model in KRA's tax-filing workflow, reducing manual errors by 40%
- **Policy and practitioner tools** — interactive connectivity maps, job-matching systems, and data products designed for African contexts where infrastructure constraints are real, not theoretical

---

## Stack

**Languages & Analysis**  
Python · JavaScript · TypeScript · SQL · Jupyter · Pandas · Matplotlib

**Frameworks & Products**  
React · Next.js · Vite · Tailwind CSS

**Automation & APIs**  
n8n · Apify · Notion API · Gmail API · LinkedIn (harvestapi) · OpenAI · Gemini

**Data & Research**  
ILO ILOSTAT · World Bank WDI · Qualitative fieldwork · Policy brief writing

---

## Featured Projects

### `ai-governance-africa` — AI Displacement as Systemic Risk in Kenya
> *Most AI safety research focuses on technical alignment. This project focuses on what happens to societies when AI disrupts labour markets faster than institutions can adapt.*

**Problem:** Kenya's 86% informality rate means workforce protection clauses in AI legislation cannot reach the workers most exposed to automation. Existing governance frameworks are designed for formal employment relationships that represent a minority of actual workers.

**Stack:** Python · Jupyter · ILO ILOSTAT · World Bank WDI · Pandas

**Output:** Three-part analysis — automation vulnerability by occupation, gender bias in AI training data, naming bias in AI systems. Essay published on EA Forum. Individual petition submitted to Kenya Senate, proposing three amendments to Section 33 of the AI Bill 2026.

→ [View repository](https://github.com/wafspaul/ai-governance-africa) · [Read the essay](https://forum.effectivealtruism.org/posts/MfjuFPKxBiq4FdBkb/ai-displacement-in-kenya-a-governance-problem-disguised-as)

---

### `ai-governance-radar` — Automated AI Safety Opportunity Monitor
> *A weekly intelligence pipeline that monitors AISafety.com, 80k Hours, and related sources — scores opportunities against Global South program management criteria — and logs everything to Notion.*

**Problem:** Relevant AI safety fellowships, grants, and roles are scattered across a dozen sources. Manual monitoring misses items and creates noise. The scoring logic needs to reflect the profile of someone bridging AI safety and development practice, not a Western ML researcher.

**Stack:** n8n · Apify (rag-web-browser) · Notion API · Gmail API · JavaScript

**Engineering detail:** Parallel Apify calls via `Promise.all()` to stay within n8n's 60-second Code node limit. Career Hub-calibrated scoring model with 10 signal types (AI safety core, Africa geography, role match, funding type, seniority deductions). Deduplication against Notion database on every run.

→ [View repository](https://github.com/wafspaul/ai-governance-radar)

---

### `kazi-pap` — AI-Assisted Job Matching for Kenya's Informal Economy
> *A tool that helps Kenyan job seekers navigate digital work platforms — built around the reality that most users access the internet on mobile, often on constrained data.*

**Problem:** Kenya's digital job platforms assume literacy, reliable connectivity, and familiarity with formal employment conventions. For the 17 million informal workers the platforms are theoretically designed to serve, these assumptions eliminate most of the addressable market.

**Stack:** TypeScript · React · Gemini API · Mobile-first design

→ [Live at paulwamocha.work](https://paulwamocha.work)

---

## Writing & Policy

- [AI Displacement in Kenya: A Governance Problem Disguised as an Economic One](https://forum.effectivealtruism.org/posts/MfjuFPKxBiq4FdBkb/ai-displacement-in-kenya-a-governance-problem-disguised-as) — EA Forum, May 2026
- [Kenya AI Bill 2026 — Individual Senate Petition, Section 33](https://forum.effectivealtruism.org/posts/MfjuFPKxBiq4FdBkb/ai-displacement-in-kenya-a-governance-problem-disguised-as) — May 2026
- [AI Displacement in Kenya](https://www.linkedin.com/pulse/ai-displacement-kenya-governance-problem-disguised-economic-wamocha-rbtxf) — LinkedIn Newsletter, May 2026

---

## Affiliations

Successif AI Safety Programme · BlueDot Future of AI · Independent Researcher

---

## Contact

wamochapaul@gmail.com · [linkedin.com/in/paulwamocha](https://linkedin.com/in/paulwamocha) · [paulwamocha.work](https://paulwamocha.work)
