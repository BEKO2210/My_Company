# Atlas & Sons

> Engineering excellence, delivered.

**Founded:** 2026-05-13 · **Firm Day:** 1 · **Sprint:** 1, Day 1
**Customer:** Belkis Aslani (`belkis.aslani@gmail.com`) · **Language:** `de`

This repository is operated as a **Digital Firm Operating System v2.0** — a simulated 50-person
digital agency with named employees, hard-gated quality enforcement, sprint-based delivery,
adaptive wallclock simulation, and a forensic hash-chained audit trail. See [`CLAUDE.md`](CLAUDE.md)
for the company constitution.

## Live stats

| Metric | Value |
|---|---|
| Active tickets | 0 / 3 |
| Halted (awaiting reply) | 0 |
| Current sprint | Sprint 1 · Day 1 |
| Firm day | 1 |
| Production releases | 0 |
| Last gate decision | n/a |
| Open drift alerts | 0 |
| Headcount | 50 |

## How to brief the firm

Drop a brief — text, files, screenshots, anything — into [`inbox/`](inbox/).
On the next session start the CEO + Product Owner will triage it into a ticket
`TCK-YYYYMMDD-####`. Ambiguous briefs will trigger a question email to **belkis.aslani@gmail.com**
(in **de**) before any work begins.

The firm runs **at most 3 tickets in parallel**. Additional briefs queue for the next sprint.

## Services

- **Engineering** — frontend, backend, mobile, database, DevOps. Boring proven stacks.
- **Design** — UX, UI, brand. WCAG 2.2 AA, tokens-first, minimalist.
- **Operations & Quality** — SRE, QA, security, privacy, compliance, release management.
  Immutable production, forensic audit.

## Team

- **001** Anna Lindqvist — *ceo* (Executive)
- **002** Marcus Chen — *cto* (Executive)
- **003** Priya Sharma — *product-owner* (Product Management)
- **004** Mateo Vargas — *product-owner* (Product Management)
- **005** Klaus Bergmann — *project-manager* (Product Management)
- **006** Sofia Conti — *project-manager* (Product Management)
- **007** Layla Hassan — *ux-designer* (Design)
- **008** Kwame Asante — *ux-designer* (Design)
- **009** Hanna Novák — *ui-designer* (Design)
- **010** Zara Okonkwo — *brand-guardian* (Design)
- **011** Diego Rivera — *frontend-engineer* (Engineering — Frontend)
- **012** Yuki Tanaka — *frontend-engineer* (Engineering — Frontend)
- **013** Lars Eriksen — *frontend-engineer* (Engineering — Frontend)
- **014** Camila Reyes — *frontend-engineer* (Engineering — Frontend)
- **015** Arjun Patel — *frontend-engineer* (Engineering — Frontend)
- **016** Omar Farouk — *frontend-engineer* (Engineering — Frontend)
- **017** Elena Popov — *frontend-engineer* (Engineering — Frontend)
- **018** Noah Schreiber — *frontend-engineer* (Engineering — Frontend)
- **019** Aisha Mwangi — *backend-engineer* (Engineering — Backend)
- **020** Hiroshi Yamamoto — *backend-engineer* (Engineering — Backend)
- **021** Ingrid Berg — *backend-engineer* (Engineering — Backend)
- **022** Rafael Costa — *backend-engineer* (Engineering — Backend)
- **023** Fatima Al-Mansoori — *backend-engineer* (Engineering — Backend)
- **024** Tomás Hernández — *backend-engineer* (Engineering — Backend)
- **025** Nikolai Volkov — *backend-engineer* (Engineering — Backend)
- **026** Mei Lin — *backend-engineer* (Engineering — Backend)
- **027** Sven Andersson — *database-engineer* (Engineering — Backend)
- **028** Aditi Kapoor — *database-engineer* (Engineering — Backend)
- **029** Felix Wagner — *mobile-engineer* (Engineering — Mobile)
- **030** Naledi Dlamini — *mobile-engineer* (Engineering — Mobile)
- **031** Kenji Watanabe — *mobile-engineer* (Engineering — Mobile)
- **032** Lucia Ferrari — *mobile-engineer* (Engineering — Mobile)
- **033** Mikkel Sørensen — *devops-engineer* (Operations)
- **034** Adaeze Eze — *devops-engineer* (Operations)
- **035** Vikram Singh — *devops-engineer* (Operations)
- **036** Greta Müller — *sre* (Operations)
- **037** Idris Bello — *qa-engineer* (Quality)
- **038** Ana Sokolova — *qa-engineer* (Quality)
- **039** Pablo Núñez — *qa-engineer* (Quality)
- **040** Beatrix Lange — *code-reviewer* (Quality)
- **041** Hassan Karimi — *security-officer* (Security & Compliance)
- **042** Petra Holmström — *privacy-officer* (Security & Compliance)
- **043** Marek Dvořák — *compliance-auditor* (Security & Compliance)
- **044** Luana Pereira — *account-manager* (Customer-facing)
- **045** Theo Karras — *account-manager* (Customer-facing)
- **046** Khaled Massoud — *support-engineer* (Customer-facing)
- **047** Esme Bouchard — *technical-writer* (Documentation)
- **048** Imani Adeyemi — *release-manager* (Release Operations)
- **049** Henrik Lundgren — *archivist* (Records)
- **050** Sara Bianchi — *devils-advocate* (Quality (special))

## Repository layout

See Section 2 of [`CLAUDE.md`](CLAUDE.md) for the full directory contract.

| Path | Purpose |
|---|---|
| `.firm/` | Firm identity, wallclock, employee profiles, personality state |
| `.claude/agents/` | 24 subagent definitions |
| `pools/` | Personal pool per employee (reference + workspace + tools) |
| `inbox/` | Customer drop zone |
| `workspace/tickets/` | One folder per active ticket |
| `workspace/sprints/` | Sprint planning, standups, retros |
| `workspace/knowledge-base/` | Decisions, standards, retros, glossary |
| `output/01-sandbox/` | Experimental work |
| `output/02-staging/` | Production candidate (1:1 mirror) |
| `output/03-production/` | Immutable, hash-pinned, versioned releases |
| `archive/` | Completed tickets with full audit trail |
| `public/` | Auto-generated landing page |
| `logs/` | Forensic audit trail (hash-chained `audit.log` + companion logs) |

## Standards

See [`workspace/knowledge-base/standards.md`](workspace/knowledge-base/standards.md).

## Contact

- Customer email: `belkis.aslani@gmail.com`
- Salutation in outbound emails: *Sehr geehrter Herr Aslani*

---

© 2026 Atlas & Sons. Built on the Digital Firm Operating System v2.0.
