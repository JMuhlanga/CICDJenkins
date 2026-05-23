# Task 02 — Environment Variables & Post Actions

**Difficulty:** Beginner–Intermediate  
**Concepts:** `environment`, `post`, `always`, `success`, `failure`, `archiveArtifacts`

---

## Goal

Build a pipeline that uses environment variables to configure itself and reacts differently depending on whether it succeeded or failed.

---

## Requirements

1. Define these **pipeline-level** environment variables:
   - `APP_NAME` = `"my-app"`
   - `VERSION`  = `"2.0.0"`

2. **Stage "Build"** — create a file called `release-notes.txt` containing:
   ```
   App: <APP_NAME>
   Version: <VERSION>
   Build: <BUILD_NUMBER>
   ```
   (use the env vars in the shell command)

3. **Stage "Test"** — print `Testing ${APP_NAME} v${VERSION}...` using `echo`

4. Add a **`post`** block with:
   - `always` — archive `release-notes.txt` as a build artifact
   - `success` — print `Build succeeded!`
   - `failure` — print `Build failed! Check the logs.`

---

## Acceptance Criteria

- [ ] `release-notes.txt` contains the correct values when downloaded from Jenkins
- [ ] The `always` block runs even when you manually break the Test stage
- [ ] The `success` message appears in green runs; the `failure` message in red ones

---

## Hints

<details>
<summary>Hint 1 — writing a file in shell</summary>

```sh
cat > release-notes.txt << EOF
App: $APP_NAME
Version: $VERSION
Build: $BUILD_NUMBER
EOF
```
</details>

<details>
<summary>Hint 2 — archiveArtifacts</summary>

```groovy
archiveArtifacts artifacts: 'release-notes.txt'
```
</details>

<details>
<summary>Hint 3 — simulate failure</summary>

Add `sh 'exit 1'` anywhere in a stage to make it fail on purpose.
</details>

---

## Solution

Check `solution/Jenkinsfile` once you've tried it yourself.
