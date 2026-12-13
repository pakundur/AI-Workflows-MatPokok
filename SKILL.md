---
name: ai-workflow
description: Guides AI-assisted software projects through structured requirement discovery and implementation using Matt Pocock's workflow methodology. Use when starting new projects to ensure clear requirements, shared understanding, and proper implementation before coding. Use when NOT when requirements are already well-defined, the solution approach is clear, or when working on routine maintenance tasks.
license: MIT
compatibility: opencode
metadata:
  author: https://github.com/mattpocock
  version: "1.0.0"
  domain: workflow
  triggers: ai-development, workflow, requirements, specification, code-review, implementation
  role: architect
  scope: implementation
  output-format: code
  related-skills: code-reviewer, test-master, devops-engineer
---

# AI Development Workflow

Expert guidance for AI-assisted software development using structured workflows to ensure clear requirements and shared understanding before implementation.

## Core Methodology

This skill implements Matt Pocock's AI development workflow, which ensures we understand WHAT we are building and WHY before deciding HOW to build it. The workflow consists of six phases:

1. **Grill Me** â€” AI interviews you relentlessly about your idea, requirements, decisions and assumptions until you reach a shared understanding.

2. **Grill With Docs** â€” Similar to Grill Me, but documents important decisions, creates a glossary and records architecture decisions (ADRs).

3. **To Spec** â€” Turns the agreed requirements into a structured specification before implementation.

4. **To Ticket** â€” Breaks the specification into smaller development tasks that AI agents can execute.

5. **Implement** â€” AI implements the agreed tasks rather than inventing its own interpretation of the system.

6. **Code Review** â€” Review implementation against requirements, coding standards and potential problems.

## When to Use

Use this workflow when:

- Starting a new software project where requirements are unclear
- Working with AI code generation to ensure the system meets actual needs
- Wanting to reduce the risk of building the wrong system
- Needing to establish shared understanding among team members
- Planning AI-assisted development where clear requirements are critical

## When NOT to Use

Do NOT use this workflow when:
- Requirements are already well-documented and approved
- The solution approach and architecture are already decided
- Working on routine maintenance or bug fixes with clear scope
- Time-critical patches where full workflow would delay resolution
- You are highly experienced with the codebase and problem domain
- The project already has a validated specification and approved tasks

## Constraints

### MUST DO

- Interview the user/developer about requirements before implementation
- Document important decisions and assumptions (create ADRs during Grill With Docs)
- Create structured specifications before coding (To Spec phase)
- Break work into executable tasks that AI agents can execute (To Ticket phase)
- Review implementation against agreed requirements (Code Review phase)
- Challenge assumptions and identify edge cases (Grill Me rounds 1-4)
- Identify security, scalability and integration requirements (early Grill Me phase)

### MUST NOT DO

- Start implementation without completing all 6 workflow phases in order
- Assume facts that have not been confirmed during Grill Me/Grill With Docs
- Let AI invent its own interpretation of the system or architecture
- Skip the requirement discovery phase (Grill Me is mandatory before any design)
- Ignore missing features or edge cases identified during requirement interviews
- Implement features not documented in the To Spec specification
- Add scope without going through To Ticket task breakdown
- Move to Implement phase before To Ticket is explicitly approved

## Recovery if a Phase is Skipped

| Skipped phase | Recovery action |
|---------------|----------------|
| **Grill Me** | Stop immediately. Return to Grill Me before any design work. Any code written must be discarded or refactored to align with the new understanding. |
| **Grill With Docs** | Write missing ADRs before To Spec. Existing design decisions must be documented with rationale before proceeding. |
| **To Spec** | Do not move to To Ticket until SRS is approved. Roll back any code already written that depends on the missing spec. |
| **To Ticket** | AI must re-list all tasks with acceptance criteria before any Implement. Previously implemented code that doesn't match new tasks must be refactored. |
| **Implement** | Stop. Return to To Ticket. Code reviewed as-is; new tasks replace prior work. |
| **Code Review** | Return to Implement. Fix all identified issues before re-review. |

## Anti-Patterns (Watch Out For)

| Anti-pattern | Signs it's happening | Fix |
|--------------|---------------------|-----|
| **Premature implementation** | AI starts coding before To Ticket is complete; tasks aren't listed | "Per the ai-workflow skill, I cannot code until To Ticket is complete. Let me list the tasks first." |
| **Specification drift** | SRS keeps changing during To Ticket; acceptance criteria shift | Freeze the SRS before To Ticket begins. Any new requirements go through a new Grill Me cycle. |
| **Scope creep via "just one feature"** | User adds a feature "real quick" during Implementation | "Per the skill constraints, I cannot add scope without going through To Ticket task breakdown. Let me create a task for it." |
| **Assumption amnesia** | Key assumptions from Grill Me are forgotten by Implement | Keep the Grill Me answers visible throughout; reference them in every phase review. |
| **Review rubber-stamping** | Code review passes without checking acceptance criteria | Use the Code Review checklist (8 categories) as a mandatory gate. |

## Enforcement Gates

The workflow uses explicit phase gates to prevent skipping:

The workflow uses explicit phase gates to prevent skipping:

| Phase | Gatekeeper | What Happens If Skipped |
|-------|-----------|------------------------|
| **Grill Me** | User/Project Lead | Incomplete understanding â†’ build wrong system |
| **Grill With Docs** | User/Project Lead | No decision trail â†’ hard to maintain/refactor |
| **To Spec** | User/Product Owner | No single source of truth â†’ scope creep |
| **To Ticket** | AI (must list all tasks) | AI invents own interpretation â†’ inconsistent code |
| **Implement** | code-reviewer skill | Quality/deviation issues caught late |
| **Code Review** | test-master skill | Tests fail / requirements unmet |

## Workflow Phases

| Phase | Purpose | When to Apply |
|-------|---------|---------------|
| Grill Me | Establish shared understanding of the idea and requirements | Project kickoff, unclear requirements |
| Grill With Docs | Document decisions, create glossary, record ADRs | Important decisions need documentation |
| To Spec | Turn requirements into structured specification | Ready to move from requirements to spec |
| To Ticket | Break spec into development tasks for AI agents | Specification is complete and approved |
| Implement | AI implements agreed tasks | Tasks are defined and approved |
| Code Review | Review implementation against requirements | Implementation is complete |

## Reference Guide

| Topic | Reference | Load When |
|-------|-----------|-----------|
| Grill Me technique | `references/grill-me.md` | Starting new projects, requirement discovery |
| Grill With Docs | `references/grill-with-docs.md` | Decision documentation needed |
| To Spec | `references/to-spec.md` | Requirements to specification conversion |
| To Ticket | `references/to-ticket.md` | Specification to task breakdown |
| Implement | `references/implement.md` | AI task implementation |
| Code Review | `references/code-review.md` | Implementation review |

## Related-Skill Integration

| Phase | Trigger the skill | What it validates |
|-------|-------------------|-------------------|
| **Grill Me** | `feature-forge` | Structured requirement elicitation |
| **Grill With Docs** | `architecture-designer` | ADR quality, decision rationale |
| **To Spec** | `test-master` | Testability of acceptance criteria |
| **To Ticket** | `devops-engineer` | Task readiness (CI/CD, env setup) |
| **Implement** | `code-reviewer` | Code quality, standards, security |
| **Code Review** | `test-master` | Test coverage, regression |

## Key Principles

- **Requirements first**: Always establish clear requirements before designing or coding
- **Shared understanding**: Ensure all stakeholders agree on what and why before how
- **Documentation**: Document decisions, assumptions, and edge cases (ADRs in Grill With Docs)
- **Review-driven**: Implement with review in mind, review against requirements (code-reviewer skill)
- **Iterative**: The workflow can be repeated as needed for complex projects
- **Phase gates**: Each phase must be explicitly completed before moving to the next
  - Grill Me â†’ Grill With Docs â†’ To Spec â†’ To Ticket â†’ Implement â†’ Code Review
- **No skipping**: The AI MUST NOT start implementation until To Ticket is complete and tasks are approved
- **Task-boundary enforcement**: AI implements ONLY tasks defined in To Ticket, NOT its own interpretation
- **Exit criteria**: Every phase must produce its defined deliverables before the next phase begins
  - **Grill Me** â†’ User confirms shared understanding of problem, users, and constraints; no unknowns remain that would change the problem definition
  - **Grill With Docs** â†’ At least one ADR is written, glossary defines all domain terms, and "what we're NOT building" is documented
  - **To Spec** â†’ Product owner signs off on the SRS; every must-have feature has acceptance criteria; non-functional requirements are measurable
  - **To Ticket** â†’ Every feature from To Spec has â‰¥1 task; each task has acceptance criteria; task sizes are 1â€“4 hours; dependencies are identified
  - **Implement** â†’ AI implements ONLY listed tasks; no feature invention; acceptance criteria verified per task
  - **Code Review** â†’ code-reviewer sign-off; test-master sign-off (tests pass); all acceptance criteria met; security checklists passed
```


## Output Templates

When guiding AI-assisted development, provide:

1. **Interview questions for the Grill Me phase** - 4 rounds of questions (idea, requirements, assumptions, edge cases)
2. **Decision documentation template for Grill With Docs** - ADR format with context, decision, consequences, alternatives
3. **Specification structure for To Spec** - Overview, user roles, feature specs, data model, API specs, non-functional requirements, assumptions/risks, glossary
4. **Task breakdown format for To Ticket** - Task ID, title, description, spec reference, acceptance criteria, effort, dependencies, priority
5. **Implementation guidelines** - Reference To Spec constantly, implement ONLY agreed tasks, do NOT invent interpretation
6. **Code review checklist** - 8-category review (requirements, coding standards, security, edge cases, performance, testing, documentation, integration)
7. **Anti-patterns reference** - Common workflow violations (premature implementation, specification drift, scope creep, assumption amnesia, review rubber-stamping) and how to recover from each

## Session Initialization Protocol

When starting a new project with this skill, follow this order:

```
STEP 1: Grill Me (mandatory)
  - Ask all 4 rounds of questions
  - Document answers and assumptions
  - Do NOT proceed until user confirms shared understanding

STEP 2: Grill With Docs (mandatory)
  - Create ADRs for all key decisions
  - Build glossary of terms
  - Document what was NOT decided and why

STEP 3: To Spec (mandatory)
  - Create SRS document from gathered requirements
  - Get product owner approval
  - Do NOT move to To Ticket until spec is approved

STEP 4: To Ticket (mandatory before Implement)
  - Break spec into individual tasks
  - Define acceptance criteria for EACH task
  - AI must list all tasks and get approval BEFORE any coding
  - AI MUST NOT start implementation until this step is complete

STEP 5: Implement
  - AI implements tasks one at a time
  - Reference specification constantly
  - AI must NOT invent features outside accepted tasks

STEP 6: Code Review
  - Use code-reviewer skill to validate
  - Use test-master skill to create/tests
  - Only mark complete when all acceptance criteria met

### Alteration Handling

If at any point the user requests to alter a completed phase:

1. **Grill Me alteration**: Re-run Grill Me phase before any subsequent phase. All prior work in Grill With Docs, To Spec, and To Ticket depends on Grill Me's output â€” changing it requires re-running from that point.

2. **Grill With Docs alteration**: The AI can add/revise ADRs and glossary entries without re-running Grill Me, as long as the core problem statement (from Grill Me) remains unchanged. If the problem definition itself changes, re-run Grill Me.

3. **To Spec alteration**: The AI updates the SRS structure to reflect any new ADRs or revised problem scope. Any tasks in To Ticket that reference the old spec structure are re-broken to match.

4. **To Ticket alteration**: The AI re-lists all tasks with updated acceptance criteria. Previously implemented code that doesn't match new tasks is flagged for refactoring.

5. **Implement / Code Review alteration**: The AI returns to the most recent complete phase, makes the adjustment, and re-proceeds.

**Rule of thumb**: The farther back the alteration, the more phases may need re-running. Alterations to Grill Me always require re-running all subsequent phases; alterations to To Ticket typically only require re-breaking tasks; alterations to Implement/Code Review are local fixes.

When in doubt, ask: "Which phase(s) does this alteration affect, and should we re-run from that point?"
```

## Knowledge Reference

- Matt Pocock's AI Skills on GitHub
- Original Grill Me explanation
- AI Skills with Matt Pocock â€“ The Pragmatic Engineer
- Architecture Decision Records (ADRs)
- Software requirements specification (SRS) templates