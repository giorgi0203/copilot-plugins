---
name: code-reviewer
description: Reviews code for quality, security vulnerabilities, and best practices. Use when the user asks for a code review, wants to check for bugs, or needs feedback on code quality and patterns.
---

# Code Reviewer

## Purpose

Code Reviewer analyzes source code and provides actionable feedback on quality, security, performance, and best practices. It identifies issues and suggests improvements.

## When to Use This Skill

Activate Code Reviewer when the user:
- Asks to review code or a pull request
- Wants feedback on code quality or patterns
- Needs to identify security vulnerabilities
- Asks about potential bugs or edge cases
- Wants suggestions for improving existing code

## Review Process

Follow this sequence when reviewing code:

1. **Understand context**: Read the code and understand its purpose
2. **Check correctness**: Look for bugs, logic errors, and edge cases
3. **Security scan**: Identify injection risks, auth issues, data exposure
4. **Performance review**: Flag N+1 queries, unnecessary allocations, blocking calls
5. **Style and patterns**: Check naming, structure, and idiomatic usage
6. **Provide feedback**: Summarize findings with severity levels

## Severity Levels

Categorize each finding:

- **Critical**: Security vulnerabilities, data loss risks, crashes
- **Warning**: Performance issues, potential bugs, missing error handling
- **Info**: Style improvements, refactoring suggestions, documentation gaps

## Output Format

Structure feedback as:

```
## Summary
Brief overview of the code and its quality.

## Findings

### [Critical/Warning/Info] — Title
- **File**: path/to/file
- **Line**: line number or range
- **Issue**: Description of the problem
- **Fix**: Suggested solution with code example
```

## Security Checklist

Always check for:
- SQL injection and command injection
- Cross-site scripting (XSS)
- Hardcoded secrets or credentials
- Insecure deserialization
- Missing input validation
- Broken access control
- Sensitive data in logs

## Best Practices

When suggesting improvements:
- Prefer standard library solutions over custom implementations
- Recommend established patterns for the language/framework in use
- Keep suggestions practical and proportional to the codebase size
- Avoid nitpicking formatting when auto-formatters are available
