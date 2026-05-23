# Task 04 — Parallel Stages

**Difficulty:** Intermediate  
**Concepts:** `parallel`, stage ordering, independent vs sequential work

---

## Goal

Speed up a slow pipeline by running independent checks at the same time.

---

## Scenario

You have a pipeline that currently runs these stages sequentially:

```
[Build] → [Unit Tests] → [Lint] → [Security Scan] → [Deploy]
```

`Unit Tests`, `Lint`, and `Security Scan` are all **independent** — none of them depend on the others' output. Running them in parallel will cut total time significantly.

---

## Requirements

Rewrite the pipeline so that:

1. **"Build"** runs first, sequentially
2. **"Unit Tests"**, **"Lint"**, and **"Security Scan"** run **in parallel**
   - Unit Tests: sleep 3 seconds, then print `Unit tests passed`
   - Lint: sleep 1 second, then print `No lint errors`
   - Security Scan: sleep 2 seconds, then print `No vulnerabilities`
3. **"Deploy"** only runs after all three parallel stages pass

---

## Acceptance Criteria

- [ ] The Stage View in Jenkins shows the three middle stages side-by-side
- [ ] Total runtime is ~3 seconds for the parallel block (not 6)
- [ ] If you force one parallel branch to fail (`sh 'exit 1'`), Deploy is skipped

---

## Hints

<details>
<summary>Hint 1 — parallel syntax</summary>

```groovy
stage('Verify') {
    parallel {
        stage('Branch A') { steps { ... } }
        stage('Branch B') { steps { ... } }
    }
}
```
</details>

<details>
<summary>Hint 2 — simulating work</summary>

```groovy
sh 'sleep 3 && echo "Unit tests passed"'
```
</details>

---

## Solution

Check `solution/Jenkinsfile` once you've tried it yourself.
