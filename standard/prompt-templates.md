# Structured Prompting Templates

Patterns recommended by VibeSpec for interacting with AI agents to minimize ambiguity and maximize technical rigor.

## 1. Template: Debugging

```text
## ERROR CONTEXT
Error message: [paste exact message]
Stack trace: [paste stack trace]
Last relevant change: [what was recently modified]

## INVOLVED CODE[paste relevant method or class]

## WHAT I HAVE ALREADY TRIED
[list of attempted fixes to avoid redundant suggestions]

## QUESTION
What is the root cause and what is the minimum necessary fix?
Do not refactor anything beyond the specific bug.
```

## 2. Template: Refactoring

```text
## REFACTORING OBJECTIVE[What specific problem to solve: readability, duplication, coupling]

## CONSTRAINTS
- Do not change the public interface.
- Maintain compatibility with [version/platform].
- Keep all existing documentation comments.

## CODE TO REFACTOR[current code]

## OUTPUT FORMAT
Complete refactored code, followed by a list of the changes made and their justification.
```

## 3. Template: Test Generation

```text
## METHOD TO TEST
[method code]

## FRAMEWORK
[xUnit / NUnit / pytest / Jest]

## CASES TO COVER
- Happy path: [description]
- Edge cases: [list of known edge cases]
- Error cases:[what errors it should handle]

## CONSTRAINTS
No real external dependencies (use mocks/stubs for everything external).
