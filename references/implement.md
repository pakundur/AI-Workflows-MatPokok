# Implement

## Purpose

AI implements the agreed tasks rather than inventing its own interpretation of the system. This phase ensures the implementation aligns with the approved specification and requirements.

## When to Use

- After the To Ticket phase has completed and tasks are defined
- When AI needs to implement specific, defined work items
- To ensure implementation follows the agreed requirements and design
- When transitioning from planning to actual code generation

## Implementation Principles

### 1. Implement Agreed Tasks Only

- AI should implement ONLY the tasks that have been defined in the To Ticket phase
- AI MUST NOT invent its own interpretation of the system
- AI should NOT add features or functionality not in the specification
- AI should follow the acceptance criteria defined for each task

### 2. Task-First Approach

- Focus on completing one task at a time
- Do not move to the next task until the current one is complete
- Ensure each task's acceptance criteria are met before proceeding
- Document any blockers or deviations immediately

### 3. Specification Alignment

- Reference the To Spec document constantly during implementation
- All implementation decisions should trace back to the specification
- If a task seems unclear, reference the specification or return to the To Spec phase
- Document any assumptions made during implementation

### 4. Quality Standards

- Follow established coding standards and conventions
- Maintain consistency with existing codebase style
- Write code that is testable and maintainable
- Adhere to the output format and quality expectations defined in the workflow

## Implementation Workflow

### Step 1: Select Next Task

- Review the task backlog
- Select the highest priority task that is ready to start
- Ensure all dependencies for the task are complete

### Step 2: Review Task Details

- Re-read the task description and acceptance criteria
- Reference the relevant specification sections
- Confirm understanding of requirements

### Step 3: Implement the Task

- Generate code following the task requirements
- Ensure all acceptance criteria can be met
- Write code that aligns with the specification

### Step 4: Verify Completion

- Check that all acceptance criteria are satisfied
- Run any relevant tests
- Confirm the implementation matches the task description
- Document any deviations or issues

### Step 5: Mark Task Complete

- Update task status to "Done"
- Note any remaining issues or follow-up work
- Move to the next task in the backlog

## What NOT to Do

- ❌ Do not invent system architecture or design patterns not discussed
- ❌ Do not add features outside the approved specification
- ❌ Do not change requirements or acceptance criteria without approval
- ❌ Do not skip acceptance criteria verification
- ❌ Do not implement tasks out of priority order without reason

## Output Expectations

When implementing tasks, provide:

1. Code that implements the task requirements
2. Brief explanation of how the implementation meets the acceptance criteria
3. Any relevant notes about deviations from standard patterns (with justification)
4. Status update indicating task completion