# CI/CD with Jenkins

## Repository Structure

```
CICDJenkins/
├── JENKINSFILE                          ← project pipeline (Python app with pollSCM)
│
├── examples/                            ← reference Jenkinsfiles, read before practicing
│   ├── 01-hello-world/                  ← simplest possible pipeline
│   ├── 02-environment-variables/        ← env vars, built-in vars, stage-level scope
│   ├── 03-parameters/                   ← string, boolean, choice params + when
│   ├── 04-post-actions/                 ← always/success/failure/cleanup + archiveArtifacts
│   ├── 05-parallel-stages/              ← parallel branches to cut build time
│   ├── 06-docker-agent/                 ← running stages inside Docker containers
│   ├── 07-conditional-stages/           ← when: branch, environment, expression, anyOf
│   └── 08-full-python-pipeline/         ← realistic end-to-end Python app pipeline
│
└── practice/                            ← hands-on tasks, attempt before checking solution/
    ├── task-01/  — First Pipeline        (Beginner)
    ├── task-02/  — Env Vars & Post       (Beginner–Intermediate)
    ├── task-03/  — Parameterized Build   (Intermediate)
    ├── task-04/  — Parallel Stages       (Intermediate)
    └── task-05/  — Full Pipeline         (Advanced)
```

**Suggested order:** read examples 01→08 in order, then attempt practice tasks 01→05 without looking at the solution. Each task's `solution/Jenkinsfile` is there when you get stuck.

---

## What is Jenkins?

Jenkins is an open-source **automation platform** that lets you build, test, and deploy software using **Pipelines**. It can automate virtually any repetitive task in a software development workflow.

```
Developer pushes code
        │
        ▼
  ┌─────────────┐
  │   Jenkins   │  ◄── watches your repo (SCM polling / webhooks)
  │ Master/Ctrl │
  └──────┬──────┘
         │ assigns jobs
         ▼
  ┌─────────────┐
  │   Agent(s)  │  ◄── actually runs the build/test/deploy
  └─────────────┘
         │
         ▼
  Build ✓  Test ✓  Deploy ✓
```

---

## Architecture

### Master Server
The brain of Jenkins. It:
- Controls and schedules **Pipelines**
- Manages **build queues**
- Distributes jobs to Agents
- Stores build history and logs
- Hosts the web UI (`http://localhost:8080`)

### Agents / Minions
The workers that actually execute jobs. The Master delegates work to them.

#### Permanent Agents
Dedicated, always-on servers registered with the Master.
- Linux server
- Windows server

#### Cloud Agents (Ephemeral)
Spun up on demand, destroyed after the job finishes — saves resources.
- **Docker** — container spun up per job
- **Kubernetes** — pod created per job
- **AWS Fleet Manager** — EC2 instance on demand

```
Master
  ├── Permanent Agent (Linux VM)
  ├── Cloud Agent (Docker container) ← created on job start, deleted on finish
  └── Cloud Agent (K8s pod)          ← created on job start, deleted on finish
```

---

## Build Types

### 1. Freestyle Build
The simplest way to create a job — configured entirely through the Jenkins UI.

- Best for: simple one-off scripts, legacy jobs, quick experiments
- Triggered by: a schedule, a webhook, or manually
- Runs: shell scripts directly on the agent

**Limitations:** hard to version-control, not repeatable across environments.

---

### 2. Pipelines (recommended)
Defined as code using **Groovy syntax** in a `Jenkinsfile`, which lives in your repository alongside your source code.

**Why Pipelines over Freestyle?**
- Version-controlled with your code
- Reproducible across environments
- Supports complex multi-stage workflows
- Can be reviewed in pull requests

---

## The Jenkinsfile

A `Jenkinsfile` is a text file written in **Groovy** (Jenkins' scripting language) that defines your entire pipeline as code. It sits at the root of your repository.

### Skeleton structure

```groovy
pipeline {                  // top-level block — required, wraps everything
    agent any               // where to run: any available agent
    
    triggers { ... }        // when to run (optional)
    environment { ... }     // env vars available to all stages (optional)
    
    stages {                // the ordered list of phases
        stage('Name') {     // one logical phase (Build, Test, Deploy…)
            steps {         // the actual commands to run inside this stage
                ...
            }
        }
    }
    
    post { ... }            // actions to run after all stages complete (optional)
}
```

---

## Jenkinsfile Keywords Explained

### `pipeline`
The root block. Everything must live inside it.

```groovy
pipeline {
    // all your config goes here
}
```

---

### `agent`
Tells Jenkins **where** to run the pipeline (or a specific stage).

| Value | Meaning |
|---|---|
| `any` | Run on any available agent |
| `none` | Don't allocate an agent globally (define per-stage) |
| `node { label '...' }` | Run on an agent with a specific label |
| `docker { image '...' }` | Run inside a Docker container |

```groovy
// Run on any agent
agent any

// Run on a labeled agent
agent {
    node {
        label 'linux-build-server'
    }
}

// Run inside a Docker container
agent {
    docker {
        image 'node:18-alpine'
    }
}
```

---

### `triggers`
Defines **when** Jenkins automatically runs the pipeline without manual intervention.

```groovy
triggers {
    pollSCM '*/5 * * * *'   // check the repo for changes every 5 minutes
    cron 'H 2 * * 1-5'      // run at ~2am on weekdays (scheduled build)
}
```

**Cron syntax reminder:**
```
* * * * *
│ │ │ │ └── day of week (0=Sun, 6=Sat)
│ │ │ └──── month (1–12)
│ │ └────── day of month (1–31)
│ └──────── hour (0–23)
└────────── minute (0–59)

H = "hash" — Jenkins spreads load by hashing instead of everyone running at :00
```

---

### `environment`
Defines environment variables available throughout the pipeline (or within a stage).

```groovy
environment {
    APP_NAME   = 'my-app'
    DEPLOY_ENV = 'staging'
    // Secret from Jenkins credentials store:
    DB_PASSWORD = credentials('my-db-secret')
}
```

Access them in steps with `${env.APP_NAME}` or just `$APP_NAME` in shell.

---

### `stages`
A container that holds all of your `stage` blocks — the ordered list of phases your pipeline runs through.

```groovy
stages {
    stage('Build')  { ... }
    stage('Test')   { ... }
    stage('Deploy') { ... }
}
```

Pipeline flow visualization:
```
[Build] ──► [Test] ──► [Deploy]
  ✓            ✓          ✓
```
If any stage fails, subsequent stages are skipped by default.

---

### `stage`
One logical phase of your pipeline. Give it a meaningful name — it appears in the Jenkins UI.

```groovy
stage('Build') {
    steps {
        sh 'npm install'
        sh 'npm run build'
    }
}
```

---

### `steps`
The actual commands that run inside a stage. Common step types:

| Step | Description |
|---|---|
| `sh '...'` | Run a shell command (Linux/macOS) |
| `bat '...'` | Run a batch command (Windows) |
| `echo '...'` | Print a message to the console log |
| `checkout scm` | Check out source code from the SCM configured on the job |
| `withCredentials(...)` | Inject secrets into the step scope |

**Single-line vs multi-line shell:**
```groovy
steps {
    // single-line
    sh 'echo "hello"'

    // multi-line (triple single-quotes)
    sh '''
        cd myapp
        pip install -r requirements.txt
        python3 manage.py migrate
    '''
}
```

---

### `post`
Runs **after** all stages complete, regardless of success or failure. Useful for notifications and cleanup.

```groovy
post {
    always {
        echo 'Pipeline finished — runs no matter what'
    }
    success {
        echo 'Build passed!'
        // e.g. notify Slack, send email
    }
    failure {
        echo 'Build failed!'
        // e.g. alert the team
    }
    cleanup {
        // runs last, even after failure/unstable
        deleteDir()
    }
}
```

---

## Full Jenkinsfile Example (with explanations)

This is the Jenkinsfile from this project with every piece annotated:

```groovy
pipeline {
    agent any
    // ↑ Run on whichever agent is available.
    // Swap for `node { label 'my-agent' }` to target a specific machine.

    triggers {
        pollSCM '*/5 * * * *'
        // ↑ Every 5 minutes Jenkins checks if there are new commits.
        // If yes, the pipeline runs automatically.
        // For production, prefer webhooks (instant) over polling (delayed + resource use).
    }

    stages {

        stage('Build') {
            // ↑ Install dependencies — prepares the app to be run/tested.
            steps {
                echo "Building.."
                sh '''
                    cd myapp
                    pip install -r requirements.txt
                '''
                // ↑ sh ''' ... ''' runs a multi-line shell script on the agent.
            }
        }

        stage('Test') {
            // ↑ Run the app to verify it works correctly.
            steps {
                echo "Testing.."
                sh '''
                    cd myapp
                    python3 hello.py
                    python3 hello.py --name=Brad
                '''
                // ↑ Both invocations must exit with code 0 for this stage to pass.
            }
        }

        stage('Deliver') {
            // ↑ Package or deploy the application.
            steps {
                echo 'Deliver....'
                sh '''
                    echo "doing delivery stuff.."
                '''
            }
        }

    }
}
```

---

## SCM Polling vs Webhooks

| | Poll SCM | Webhook |
|---|---|---|
| How | Jenkins checks repo on a schedule | Repo calls Jenkins on every push |
| Speed | Delayed (up to poll interval) | Instant |
| Resource use | Hammers the SCM every N minutes | Zero idle cost |
| Setup | Zero config in the repo | Requires webhook URL in GitHub/GitLab |
| Best for | Quick local dev setup | Production pipelines |

**Poll SCM** — set in `triggers`:
```groovy
triggers {
    pollSCM '*/5 * * * *'   // check every 5 minutes
}
```

**Webhook** — no trigger block needed; configure the Jenkins URL in your repo's webhook settings:
```
http://<your-jenkins-host>:8080/github-webhook/
```

---

## Running Jenkins Locally with Docker

```bash
# Start Jenkins (LTS with JDK 21)
docker run -d \
  --name jenkins \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk21

# Get the initial admin password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Then open **http://localhost:8080** and paste the password.

### Expose Docker socket to Jenkins (so Jenkins can run Docker agents)

```bash
# Uses alpine/socat to forward TCP 2375 → Docker socket
docker run -d \
  --name alpine-socat \
  -p 2375:2375 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  alpine/socat:1.8.0.3 \
  TCP-LISTEN:2375,fork,reuseaddr UNIX-CONNECT:/var/run/docker.sock
```

Set `tcp://localhost:2375` as the Docker host in your Jenkins Docker plugin config.

---

## Quick Reference

```
Jenkins UI          →  http://localhost:8080
Agent port          →  50000
Jenkinsfile         →  lives at root of your repo
Groovy docs         →  https://www.jenkins.io/doc/book/pipeline/syntax/
Pipeline steps ref  →  https://www.jenkins.io/doc/pipeline/steps/
```
