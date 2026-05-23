# Task 01 — Your First Pipeline

**Difficulty:** Beginner  
**Concepts:** `pipeline`, `agent`, `stages`, `stage`, `steps`, `echo`, `sh`

---

## Goal

Create a Jenkinsfile that runs three stages and prints a message in each one.

---

## Requirements

Write a pipeline that:

1. Has a stage called **"Greet"** that prints `Hello from Jenkins!`
2. Has a stage called **"System Info"** that runs a shell command to print the current date and the current user (`whoami`)
3. Has a stage called **"Finish"** that prints `Pipeline complete.`

---

## Acceptance Criteria

- [ ] All three stages appear in the Jenkins UI Stage View
- [ ] Each stage is green (passed)
- [ ] The date and username are visible in the console log

---

## Hints

<details>
<summary>Hint 1 — structure</summary>

```
pipeline {
    agent any
    stages {
        stage('...') {
            steps { ... }
        }
    }
}
```
</details>

<details>
<summary>Hint 2 — shell commands</summary>

Use `sh 'command'` to run a shell command.  
Use `echo 'text'` to print from Groovy (no shell needed).
</details>

<details>
<summary>Hint 3 — multi-command shell block</summary>

```groovy
sh '''
    date
    whoami
'''
```
</details>

---

## Solution

Check `solution/Jenkinsfile` once you've tried it yourself.
