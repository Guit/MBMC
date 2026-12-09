# MBMC — Markdown-Bootstrapped Multi-agent Coding

> **A Markdown PRD in. A running application out.**

MBMC is an agentic development method: a single Markdown document (the PRD) is all it takes to start, frame and steer a team of AI agents all the way to a delivered, tested and documented application.

---

## Why MBMC

| The usual problem | What MBMC does |
|---|---|
| Specs are scattered across tickets, emails and meetings | **One source of truth**: the Markdown PRD |
| A single AI agent loses track on a real-size project | **Several specialized, coordinated agents**, each with its own scope |
| Generated code drifts away from the original intent | **Every deliverable is traced** back to a PRD requirement |
| "It works in my demo" | **The PRD's acceptance criteria** become the validation tests |
| Changing your mind is expensive | **Edit the PRD**, rerun, and MBMC picks up from there |

---

## How it works

```mermaid
flowchart LR
    A[📝 Markdown PRD] --> B[Bootstrap]
    B --> C[Agent team]
    C --> D[Code + Tests + Docs]
    D --> E{Matches the PRD?}
    E -- No --> C
    E -- Yes --> F[✅ Delivery]
```

1. **Markdown**: you describe the product: the need, the users, the features, the constraints and the acceptance criteria. No code, no mandatory schema.
2. **Bootstrapped**: MBMC reads the PRD and derives everything needed to start the project. Nobody configures anything by hand.
3. **Multi-agent**: the work is split across specialized agents that collaborate under supervision.
4. **Coding**: the result is a real code repository, versioned, tested and documented, which your teams take over like any other project.

---

## What you provide / what you get

| Input | Output |
|---|---|
| `PRD.md`: a structured Markdown file | Initialized, structured Git repository |
| *(optional)* technical constraints: stack, hosting, standards | Application code |
| *(optional)* existing assets: mockups, APIs, data | Automated tests linked to acceptance criteria |
| | Technical and functional documentation |
| | PRD ↔ deliverable compliance report |

---

## Quick start

1. **Write your PRD** from the template below, or from [`templates/PRD.template.md`](templates/PRD.template.md).
2. **Check that it is complete**: every feature has at least one testable acceptance criterion.
3. **Run MBMC** on the file (command and access provided during onboarding).
4. **Follow progress**: each stage produces a readable report.
5. **Sign off on the delivery** using the compliance report.

> 💡 Output quality depends directly on PRD quality. A vague acceptance criterion produces a vague feature.

---

## Writing a good PRD for MBMC

| Rule | Good | Bad |
|---|---|---|
| Testable criteria | "The user receives a confirmation email within 60 s" | "Sign-up should be smooth" |
| Explicit scope | *Out of scope* section filled in | Implicit scope |
| Declared constraints | "PostgreSQL, Azure Switzerland hosting" | Nothing, then surprises during acceptance testing |
| One feature = one ID | `F-03 CSV export` | Bullet list without IDs |
| The *what*, not the *how* | "Data can be filtered by date" | "Use DatePicker component X" (unless it's a real constraint) |

---

## FAQ

**Do I need to know how to code to use MBMC?**
Not to write the PRD. Yes to review, accept and maintain the delivered code: MBMC does not replace technical ownership.

**Is the delivered code proprietary or locked in?**
No. It is a standard repository, with no hidden dependency on MBMC at runtime.

**Can a delivered project evolve?**
Yes. Update the PRD (new features, changed criteria) and MBMC resumes from the existing repository.

**Which stacks are supported?**
Whatever is declared in the PRD's *Technical constraints* section. If nothing is specified, MBMC picks a standard stack and explains its choice in the documentation.

**How does MBMC work internally?**
The orchestration, the agents and the control mechanisms are confidential. For a demo or a pilot, contact the team.

---

## Status

🚧 **Internal use / pilot.** The method and its tooling are the property of their authors. Restricted distribution.

---

## Contact

For a demo, a pilot or any question: *[to be completed: team name / email]*

---

## Appendix — MBMC PRD template

```markdown
# PRD — <Product name>

## 1. Context
<Why this product exists. What problem it solves. For whom.>

## 2. Target users
| Persona | Main need |
|---|---|
| <Persona 1> | <need> |

## 3. Goals
- <Measurable goal 1>
- <Measurable goal 2>

## 4. Features

### F-01 — <Feature name>
**Description**: <what the feature does, from the user's point of view>
**Acceptance criteria**:
- [ ] <testable criterion 1>
- [ ] <testable criterion 2>

### F-02 — <Feature name>
**Description**: <...>
**Acceptance criteria**:
- [ ] <...>

## 5. Technical constraints
- Stack: <imposed languages / frameworks, or "open">
- Data: <database, sources, volume>
- Hosting: <cloud, region, on-premise>
- Security / compliance: <authentication, GDPR, Swiss nFADP...>

## 6. Out of scope
- <What will NOT be done in this version>

## 7. Existing assets (optional)
- Mockups: <link>
- API: <link to spec>
- Sample data: <link>
```
