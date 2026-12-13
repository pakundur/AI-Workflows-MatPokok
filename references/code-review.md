# Code Review

## Purpose

Review implementation against requirements, coding standards and potential problems. This phase ensures the implemented code aligns with the agreed specification and maintains quality standards.

## When to Use

- After implementation is complete for a task or set of tasks
- Before marking tasks as "Done" in the To Ticket phase
- When code changes need validation before integration
- To identify potential issues, security vulnerabilities, or deviations from requirements

## Review Checklist

### 1. Requirements Alignment

- [ ] Implementation matches the task description and acceptance criteria
- [ ] All specification requirements are addressed
- [ ] No features are missing compared to the specification
- [ ] Behavior aligns with user stories and personas defined in the spec

### 2. Coding Standards

- [ ] Code follows project coding conventions and style guidelines
- [ ] Proper formatting and indentation
- [ ] Meaningful variable and function names
- [ ] Consistent code structure with existing codebase
- [ ] No code smells or anti-patterns

### 3. Security Review

- [ ] Input validation is present and effective
- [ ] Output encoding/escaping where needed
- [ ] Authentication and authorization implemented correctly
- [ ] No SQL injection, XSS, or other common vulnerabilities
- [ ] Secrets and credentials not hardcoded
- [ ] Proper error handling without exposing sensitive information

### 4. Edge Cases and Error Handling

- [ ] Expected edge cases are handled
- [ ] Error messages are user-friendly and informative
- [ ] Failure modes are graceful, not catastrophic
- [ ] Empty states and null cases are handled
- [ ] Validation errors are properly communicated

### 5. Performance and Scalability

- [ ] Performance considerations addressed for the scale expected
- [ ] Database queries are efficient (no N+1 problems)
- [ ] Asynchronous operations where appropriate
- [ ] Resource cleanup and memory management
- [ ] Scalability considerations for future growth

### 6. Testing

- [ ] Unit tests cover the implemented functionality
- [ ] Test cases align with acceptance criteria
- [ ] Test names are descriptive and meaningful
- [ ] Tests are not redundant or overlapping
- [ ] Test setup is appropriate and not overly complex

### 7. Documentation

- [ ] Code comments where complexity exists
- [ ] API endpoints documented if applicable
- [ ] Configuration requirements documented
- [ ] Assumptions documented
- [ ] CHANGELOG or version notes if appropriate

### 8. Integration Check

- [ ] Dependencies between tasks are respected
- [ ] Interface contracts match expected formats
- [ ] Data flow is correct between components
- [ ] No breaking changes to existing functionality
- [ ] Compatible with referenced specification version

## Review Process

### Step 1: Automated Checks

- Run linters and formatters
- Execute test suite
- Check for security vulnerabilities with static analysis
- Verify code style compliance

### Step 2: Manual Review

- Review code against acceptance criteria
- Check for edge cases manually
- Verify security implementations
- Assess code quality and maintainability

### Step 3: Documentation of Findings

- **Pass**: Task meets all criteria, mark as complete
- **Minor issues**: Document and either fix immediately or create follow-up task
- **Major issues**: Return to implementation phase, fix before proceeding
- **Blockers**: Stop implementation, return to requirement clarification

### Step 4: Decision

- ✅ **Approve**: Task meets all requirements, mark complete
- ⚠️ **Approve with comments**: Minor issues documented, task can proceed but noted
- ❌ **Reject**: Major issues found, return to implementation phase

## Common Issues to Catch

- Missing acceptance criteria implementation
- Inconsistent coding style with codebase
- Inefficient database queries
- Missing error handling
- Security vulnerabilities
- Tests that don't match the implemented behavior
- Integration points that don't match specifications
- Unhandled edge cases or null scenarios

## Output

After review, provide:

1. Review status (Pass/Approve with comments/Reject)
2. List of any issues found and their severity
3. Actions needed (if any) before task can be marked complete
4. Updated task status and next steps