# Resume-Optimization Workflow (LaTeX) — MANDATORY RULES

Source of truth: `resume-master.tex` (Jake Gutierrez template). Candidate: Nandanavanam Chaitanya Prasad.

## Per-JD process
1. Copy `resume-master.tex` → `resume-<jd-slug>.tex`.
2. Edit **content only** (summary, skills, bullets). **Never** change the preamble,
   fonts, sizes, margins, or layout.
3. Analyze the JD vs. the resume, find missing skills, and **ask the candidate**
   which gaps are genuinely true. Only add what they confirm. Never fabricate —
   reformulate/keyword-align, never invent experience, tools, metrics, or years.
4. Compile with `pdflatex` and **deliver the PDF** (not Markdown, not HTML).
5. Report ATS keyword coverage + honest gaps.
6. Commit `.tex` + `.pdf` to the repo.

## Hard formatting rules
- **Exactly ONE page.** If there is whitespace under Certifications, **add or expand
  honest bullets to fill it** for a tight one-page fit. If it overflows, trim wording
  or merge bullets — never spill to page 2.
- Skills stay as the **3 category lines** (Programming Languages / Automation
  Frameworks / Tools & Platforms) to preserve layout.
- **Do NOT** write "(familiarity)" / "(knowledge)" etc. beside any skill or tool.
- Keep the tightened spacing after the role heading: `\vspace{-5pt}` before
  `\resumeItemListStart`.

## MANDATORY: AI-testing bullets (every resume, every time)
- Always include **at least 2 AI-testing bullets**, and place them in the
  **top 3–4 bullets** — **never** at the bottom:
  1. **SDD** — Spec-Driven Development (SDD) workflow with Cursor/Kiro that converts
     user stories / acceptance criteria into structured, automatable test conditions.
  2. **Playwright MCP + Cursor/Kiro** — agent browsers with custom Cursor/Kiro rules
     for agent-based reconnaissance (DOM, locators) and generating Cucumber UI/API
     automation scripts aligned with framework conventions.
- If there is space, include a **3rd** AI bullet. If not, **combine all 3 ideas into
  the 2 bullets** so no content is lost.

## Standing honest facts about the candidate
- Experience ≈ 3.4 years (Aug 2023 – Present). Do not state years when a JD asks for
  more than he has; let the dates speak. Never inflate.
- Cloud: **AWS only** (certs: AWS AI Practitioner, AWS Cloud Practitioner). No Azure.
- Domain: healthcare / PBM (Evernorth via Endava). Only *light* retail/e-commerce
  exposure — never claim retail SME or buying/merchandising-tool expertise.
- Tools he uses: Jira, Confluence, Zephyr, Postman. Not HP/ALM.
- NoSQL/Cosmos DB and TOSCA: real but limited — include only when the JD calls for them.
- No LinkedIn slug confirmed yet (header currently links to a provisional slug).
