# Capstone: AI-Powered Backend Bug Triage Workflow

---

## Overview

This project automates backend bug triage and fix generation by chaining **Chat AI → CLI AI → IDE AI**. The deliverables in this document include:

- Problem statement
- Phase-by-phase instructions (Phase 1–4)
- First-pass and final prompts for each AI stage
- draw\.io diagram XML you can import into diagrams.net
- A short Proof-of-Execution checklist and recommended screenshots to capture

---

## Problem Statement

Manual debugging of backend services is repetitive and slow: developers must read logs, infer root causes, create tasks, and write fixes and tests. This workflow reduces manual effort by using AI to:

1. Analyze raw error logs and produce structured JSON bug reports
2. Convert JSON reports into developer tasks and code prompts via a CLI AI tool
3. Feed tasks into an IDE AI (e.g., GitHub Copilot) to generate the code fix and unit tests

---

## Phase 1 — Define the Task (What you will improve)

- **Task:** Speed up triage and generation of fixes for runtime exceptions (example: Java `NullPointerException`).
- **Tools (minimum two UX types):**
  - **Chat AI (ChatGPT)** — log analysis → structured JSON
  - **CLI AI (custom script or CLI wrapper)** — parse JSON → generate developer tasks/prompts
  - **IDE AI (GitHub Copilot)** — produce code fixes and unit tests inside IDE

---

## Phase 2 — Design the Workflow (60 minutes recommended)

**Data flow / Handoff rules:**

- The Chat AI output **must** be a well-formed JSON file (`bug_report.json`).
- The CLI tool reads `bug_report.json` and emits a plain-text `task_instructions.txt` suitable for pasting into an IDE comment block.
- The IDE AI uses that comment block as the prompt for code generation.

**Diagram (high-level):**



**First-pass prompts (draft):**

**Chat AI**

Analyze the following backend error log and return ONLY valid JSON with these fields:
- error_type
- file_name
- line_number
- snippet (the code snippet around the line if available)
- root_cause (short sentence)
- suggested_fix (short paragraph)

LOG:

<PASTE ERROR LOG HERE>


**CLI AI** (example CLI invocation and behavior)

```ai-bugfix --input bug_report.json --output task_instructions.txx```


The CLI should transform the JSON into a developer-facing checklist. Example output format:

```
TASK: Fix NullPointerException in UserService.java:45
- Root cause: userRepository is null
- Suggested fix: use constructor injection for userRepository
- Tests to add: unit test for when repository is uninitialized
```

**IDE AI prompt (comment block to paste into IDE):**

```java
// TASK: Fix NullPointerException in UserService.java line 45
// - Use constructor injection for userRepository
// - Add null checks or fail-fast behavior
// - Add unit test: when userRepository is null, throw IllegalStateException
```

---

## Phase 3 — Implement & Test

**Implementation checklist:**

1. Save raw log to `error.log`.
2. Run ChatGPT with the Chat AI prompt and save output to `bug_report.json`.
3. Run the CLI wrapper:

```bash
ai-bugfix --input bug_report.json --output task_instructions.txt
```

4. Open IDE, paste the `task_instructions.txt` content as a comment and let Copilot produce suggested code.
5. Run unit tests and integration tests.
6. Iterate on prompts if the generated code is incorrect or incomplete.

**Testing tips:**

- Create a minimal reproducer when possible.
- Validate that the generated unit tests fail before the fix and pass after applying the fix.

---

## Phase 4 — Document & Submit

- Finalize the diagram in draw\.io using the XML below.
- Gather screenshots described in the Proof-of-Execution checklist.
- Package files: `bug_report.json`, `task_instructions.txt`, final code diff, screenshots, and this document.

---

## Final Prompts (Ready to use)

### Chat AI — Final Prompt (copy-paste)

```
You are a precise backend engineer. Analyze the backend error log below and return ONLY valid JSON (no extra text) with these keys:
{
  "error_type": string,
  "file_name": string,
  "line_number": integer,
  "snippet": string,        // optional - include up to 5 lines around the error line if present
  "root_cause": string,
  "suggested_fix": string
}

LOG:
<PASTE THE FULL ERROR LOG HERE>
```

### CLI AI — Behavior & Invocation

```
# Example usage (implement as a small Python/Node script that reads JSON and writes a plain text checklist)
ai-bugfix --input bug_report.json --output task_instructions.txt
```

**Behavior:**

- Validate JSON structure.
- Create human-readable checklist with actionable steps.
- Optionally include a `--severity` or `--ticket` flag to tag the output.

### IDE AI — Final Prompt (paste as comment in file)

```
// TASK: Fix the following issue reported in bug_report.json
// - Follow the checklist below
TASK INSTRUCTIONS

Task Title:
Handle NullPointerException in UserService

Objective:
Fix the runtime NullPointerException occurring in UserService.printUserDetails() when currentUser is null.

Description:
The application crashes because UserService attempts to call getName() on a null currentUser object. Your task is to update the code so that it safely handles cases where the user has not been initialized.

Steps to Complete the Task:
1. Open UserService.java.
2. Locate the printUserDetails() method.
3. Add a null check for currentUser before calling currentUser.getName().
4. If currentUser is null, print a safe fallback message such as "No user is currently logged in."
5. Ensure the application does not crash when currentUser is null.

Acceptance Criteria:
- The application no longer throws a NullPointerException.
- The method behaves gracefully when currentUser is not initialized.
- Existing functionality remains unchanged when currentUser is not null.

Constraints:
- Do not change method signatures.
- Do not introduce new external libraries.

Deliverable:
Submit the updated UserService.java file or a patch showing the changes.

Deadline:
Complete the task as soon as possible.



```

---

## Sample bug_report.json

```json
{
    "bug_id": "BUG-001",
    "title": "NullPointerException when calling User.getName()",
    "type": "runtime_error",
    "severity": "high",
    "status": "open",
    "environment": {
        "language": "Java",
        "runtime": "JVM",
        "module": "UserService"
    },
    "summary": "Application crashes due to NullPointerException when attempting to access getName() on a null currentUser object.",
    "steps_to_reproduce": [
        "Start the application",
        "Invoke Main.main()",
        "Call UserService.printUserDetails() while currentUser is not initialized"
    ],
    "expected_result": "The application should handle a missing user gracefully without throwing an exception.",
    "actual_result": "A NullPointerException is thrown and the application terminates.",
    "stack_trace": "java.lang.NullPointerException: Cannot invoke \"User.getName()\" because \"this.currentUser\" is null\n    at UserService.printUserDetails(UserService.java:9)\n    at Main.main(Main.java:9)",
    "root_cause": "currentUser is null when UserService.printUserDetails() attempts to invoke getName().",
    "possible_fix": "Add a null check for currentUser before calling getName(), or ensure currentUser is initialized before use.",
    "reported_by": "automated_test",
    "report_date": "2025-12-10"
}
```

---

## Proof-of-Execution Checklist (Screenshots to capture)

1. `error.log` open with the raw error (terminal or editor).

  ![Initial Run with Error](initial-run-with-error.png)

2. Chat AI response showing the raw JSON (or `bug_report.json` saved).

  ![Prompt to Generate Bug Report](prompt-to-generate-bug-report.png)

3. CLI invocation and its output `task_instructions.txt` in terminal.

  ![Prompt to Generate Task Instructions](prompt-to-generate-task-instructions.png)

4. IDE screenshot with the pasted comment block and Copilot suggestions.

  ![IDE AI Fix](IDE-AI-Fix.png)

5. Test run showing passing tests (e.g., `mvn test` or `gradle test`).

  ![Fixed Run](fixed_run.png)

---

## Notes & Tips

- Keep the Chat AI output strictly machine-readable (JSON only) for reliable automation.
- If Copilot's suggestions are off, iterate by making the `task_instructions.txt` more specific (include exact method signatures or desired behavior).
- You can extend this to other error types or languages — just adjust prompts and the JSON schema.

---



