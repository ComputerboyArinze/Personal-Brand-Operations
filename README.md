# Personal Brand Operations

A centralized operating system for coordinating the owner's personal-brand departments.

## Authority
- **Brand Owner:** Sets priorities, provides direction, and gives final approval.
- **Project Manager HQ:** Coordinates work, delegates assignments, tracks progress, resolves dependencies, and reports to the Brand Owner.
- **Departments:** Execute specialist work and report progress and deliverables to Project Manager HQ.

## Departments
1. **Software Engineering HQ** — software projects, technical research, architecture, code, and technical documentation.
2. **Brand Strategy & Design** — positioning, messaging, identity, and visual direction.
3. **Video & Image Studio** — video, image, editing, thumbnails, and creative production.
4. **Social Media Management** — platform strategy, content scheduling, publishing, and engagement.

## Communication flow
1. Brand Owner gives requests and priorities to Project Manager HQ.
2. Project Manager HQ creates assignments using the standard fields in `docs/WORKFLOW.md`.
3. Departments execute in their own ChatGPT Projects and return updates and deliverables.
4. Project Manager HQ records the authoritative status and decisions in this repository and/or the shared Notion workspace.
5. Project Manager HQ reports consolidated progress and requests approval where needed.

Departments do not assume that another department has received a handover. A handover is complete only when it is explicitly recorded and acknowledged.

## System of record
- **ChatGPT Projects:** Separate working context and specialist execution.
- **Notion:** Shared task coordination, live status, and cross-department visibility.
- **GitHub:** Version-controlled operating documents, durable decisions, and technical assets.

These systems do not automatically synchronize. Updates must be explicitly written or transferred; never claim a sync or handover that has not happened.

## Repository structure
- `tasks.md` — task register and assignment status.
- `decisions.md` — approved operating decisions.
- `log.md` — chronological activity and handover record.
- `docs/WORKFLOW.md` — assignment, reporting, and handover standards.

## Operating principles
- The Brand Owner retains final authority.
- No fabricated progress, approvals, testing, or handovers.
- Use clear owners, deliverables, dependencies, and acceptance criteria.
- Prefer free/open-source tools and respect budget and device constraints.
- Record material decisions and changes so work can continue across separate Projects.
