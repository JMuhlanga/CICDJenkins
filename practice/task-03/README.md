# Task 03 — Parameterized Build

**Difficulty:** Intermediate  
**Concepts:** `parameters`, `when`, `expression`, `input`, `choice`, `booleanParam`, `string`

---

## Goal

Create a pipeline where the caller controls what happens by filling in a form before the build runs.

---

## Requirements

Define three parameters:

| Name | Type | Default | Description |
|---|---|---|---|
| `TARGET_ENV` | choice | `staging` | Options: `staging`, `production` |
| `RUN_TESTS` | booleanParam | `true` | Whether to run the test stage |
| `GREETING` | string | `Hello` | A custom greeting word |

Then build these stages:

1. **"Greet"** — print `<GREETING>, deploying to <TARGET_ENV>!`
2. **"Test"** — only runs when `RUN_TESTS` is `true`. Print `Running tests...`
3. **"Deploy to Staging"** — only runs when `TARGET_ENV == 'staging'`. Print `Deploying to staging.`
4. **"Approval"** — only runs when `TARGET_ENV == 'production'`. Use `input` to pause and ask for human approval.
5. **"Deploy to Production"** — only runs when `TARGET_ENV == 'production'`. Print `Deploying to production.`

---

## Acceptance Criteria

- [ ] Clicking "Build with Parameters" shows a form with the three fields
- [ ] When `RUN_TESTS` is unchecked, the Test stage is skipped (grey, not red)
- [ ] Choosing `production` triggers the Approval stage and pauses the pipeline
- [ ] Choosing `staging` skips both Approval and Deploy to Production

---

## Hints

<details>
<summary>Hint 1 — referencing parameters</summary>

Use `${params.PARAM_NAME}` in Groovy strings or `$PARAM_NAME` in `sh` blocks.
</details>

<details>
<summary>Hint 2 — when with expression</summary>

```groovy
when {
    expression { return params.RUN_TESTS == true }
}
```
</details>

<details>
<summary>Hint 3 — input step</summary>

```groovy
input message: 'Proceed to production?', ok: 'Deploy'
```
</details>

---

## Solution

Check `solution/Jenkinsfile` once you've tried it yourself.
