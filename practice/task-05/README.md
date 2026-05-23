# Task 05 — Full Pipeline Challenge

**Difficulty:** Advanced  
**Concepts:** all previous concepts combined + `pollSCM`, `currentBuild`, `archiveArtifacts`

---

## Goal

Build a complete, production-style pipeline from scratch without looking at the examples.

---

## Scenario

You are setting up CI/CD for a small web app. The repo has:
- `app.py` — main application file
- `requirements.txt` — dependencies
- `tests/` — test directory

---

## Requirements

Build a Jenkinsfile that:

### Parameters
- `DEPLOY_ENV` — choice: `staging` / `production` (default: `staging`)
- `SKIP_TESTS` — boolean (default: `false`)

### Environment Variables
- `APP_NAME = "web-app"`
- `ARTIFACT_NAME` — dynamically set to `"${APP_NAME}-build-${BUILD_NUMBER}.tar.gz"`

### Triggers
- Poll SCM every 5 minutes

### Stages

| Stage | Condition | What it does |
|---|---|---|
| Install | always | `pip install -r requirements.txt` |
| Test | `SKIP_TESTS == false` | `python -m pytest tests/` |
| Build Artifact | always | `tar -czf $ARTIFACT_NAME app.py` |
| Deploy Staging | `DEPLOY_ENV == staging` | Print `Deploying to staging...` |
| Approval | `DEPLOY_ENV == production` | `input` — ask for human approval |
| Deploy Production | `DEPLOY_ENV == production` | Print `Deploying to production...` |

### Post
- `always` — archive `*.tar.gz`, print the build result and duration
- `success` — print a congratulations message
- `failure` — print a failure alert
- `cleanup` — delete `*.tar.gz` and any temp files

---

## Acceptance Criteria

- [ ] Pipeline runs end-to-end without errors on a clean agent
- [ ] Skipping tests works correctly via the parameter
- [ ] Production path pauses for approval before deploying
- [ ] Artifact is downloadable from Jenkins after a successful build
- [ ] Post cleanup removes the artifact from the workspace

---

## Tips

- Look at example `08-full-python-pipeline` if you get stuck
- Test with `staging` first — production adds the manual approval step
- Use `currentBuild.currentResult` and `currentBuild.durationString` in the post block

---

## Solution

Check `solution/Jenkinsfile` once you've tried it yourself.
