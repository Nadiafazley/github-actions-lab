# Tutorial 21 — GitHub Actions

## Student Information

- **Matric Number:** 300160
- **Name:** Nadia Farhana Binti Mohd Fazley

---

## 1. Objective

By the end of this tutorial, students should be able to:

1. Explain the difference between a workflow, job, and step.
2. Create a simple GitHub Actions workflow.
3. Observe how jobs can run in parallel while steps run sequentially within a job.
4. Modify the workflow to add a job dependency using `needs`.

---

## 2. Repository

**Repository Name:** `github-actions-lab`

**Visibility:** Public

**Workflow File:**

```text
.github/workflows/lab-actions.yml
```

---

## 3. GitHub Actions Concepts

### 3.1 Workflow

A **workflow** is an automated process defined in a YAML file. It can contain one or more jobs and is triggered by events such as a push to the repository.

In this tutorial, the workflow is named:

```yaml
name: Workflow vs Job vs Step Lab
```

The workflow is stored inside:

```text
.github/workflows/lab-actions.yml
```

GitHub requires workflow files to be stored in the `.github/workflows` directory.

### 3.2 Job

A **job** is a collection of steps that runs on a runner. In this tutorial, there are two jobs:

```text
job-one
job-two
```

Each job uses:

```yaml
runs-on: ubuntu-latest
```

By default, jobs without dependencies can run independently and in parallel.

### 3.3 Step

A **step** is an individual task inside a job. Steps are executed sequentially within the job.

For example:

```yaml
steps:
  - name: Step 1 - Print message
    run: echo "This is Step 1 in Job One"

  - name: Step 2 - Print another message
    run: echo "This is Step 2 in Job One"
```

The first step runs before the second step.

---

# 4. Part B — First GitHub Actions Workflow

The first version of `lab-actions.yml` was:

```yaml
name: Workflow vs Job vs Step Lab

on: push

jobs:
  job-one:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job One"

      - name: Step 2 - Print another message
        run: echo "This is Step 2 in Job One"

  job-two:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job Two"
```

The workflow is triggered whenever a push is made to the repository.

---

# 5. Part C — Observing the Execution

After committing the workflow file, GitHub Actions automatically started a workflow run.

The workflow displayed two jobs:

```text
job-one
job-two
```

Both jobs completed successfully.

### Job One

The steps were executed from top to bottom:

```text
Step 1 - Print message
        ↓
Step 2 - Print another message
```

### Job Two

Job Two contained one step:

```text
Step 1 - Print message
```

Since the two jobs had no dependency, they could run independently.

---

# 6. Part D — Adding a Job Dependency

The workflow was then modified so that `job-two` depends on `job-one`.

The updated section is:

```yaml
job-two:
  needs: job-one
  runs-on: ubuntu-latest
  steps:
    - name: Step 1 - Print message
      run: echo "Job Two runs after Job One"
```

The complete updated workflow is:

```yaml
name: Workflow vs Job vs Step Lab

on: push

jobs:
  job-one:
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "This is Step 1 in Job One"

      - name: Step 2 - Print another message
        run: echo "This is Step 2 in Job One"

  job-two:
    needs: job-one
    runs-on: ubuntu-latest
    steps:
      - name: Step 1 - Print message
        run: echo "Job Two runs after Job One"
```

The `needs` keyword creates a dependency between jobs. Therefore, `job-two` waits for `job-one` to complete successfully before starting.

---

# 7. Part E — Comparing the Results

## Before Adding `needs`

The jobs were independent:

```text
       ┌─────────────┐
       │   job-one   │
       └─────────────┘

       ┌─────────────┐
       │   job-two   │
       └─────────────┘
```

Both jobs could run independently.

## After Adding `needs`

The jobs became dependent:

```text
┌─────────────┐       ┌─────────────┐
│   job-one   │ ────> │   job-two   │
└─────────────┘       └─────────────┘
```

`job-two` waits for `job-one` to finish.

This demonstrates the difference between parallel and sequential job execution in GitHub Actions. GitHub documentation describes `needs` as the mechanism for specifying jobs that must complete successfully before another job runs.

---

# 8. Workflow Structure

The workflow can be understood as:

```text
Workflow
│
├── job-one
│   ├── Step 1
│   └── Step 2
│
└── job-two
    └── Step 1
```

After adding the dependency:

```text
Workflow
│
├── job-one
│   ├── Step 1
│   └── Step 2
│
└── job-two
    └── Step 1
       ↑
     needs
       │
    job-one
```

---

# 9. Submission Screenshots

## Screenshot 1 — Workflow Page

The GitHub Actions workflow page shows two successful workflow runs:

- `Add GitHub Actions workflow with two jobs`
- `Update lab-actions.yml`

<img width="1452" height="347" alt="image" src="https://github.com/user-attachments/assets/d436a67d-d885-469c-868a-d90ba8fc708e" />


---

## Screenshot 2 — Initial Job Execution

The initial workflow execution shows:

- `job-one`
- `job-two`
- Both jobs completed successfully.
  
<img width="1097" height="515" alt="image" src="https://github.com/user-attachments/assets/e695d18a-8c59-4277-a0a7-52f49dd1743f" />


---

## Screenshot 3 — Job Dependency

The updated workflow shows the dependency between:

```text
job-one → job-two
```

This demonstrates that `job-two` runs after `job-one`.

<img width="1307" height="552" alt="image" src="https://github.com/user-attachments/assets/e0fb85a0-d8ff-4b2c-83f4-94b2a3d3bd7e" />


---

# 10. Result

The GitHub Actions workflow was successfully created and executed.

The tutorial demonstrated:

- A workflow containing multiple jobs.
- Multiple steps inside a job.
- Sequential execution of steps.
- Independent jobs that can run in parallel.
- Job dependencies using `needs`.
- Sequential execution between dependent jobs.

All workflow runs completed successfully with a green check mark.

---

# 11. Conclusion

This tutorial provided an introduction to GitHub Actions and its basic structure.

A **workflow** defines the overall automated process, a **job** contains a group of steps that runs on a runner, and a **step** performs an individual command or action.

The first workflow demonstrated independent jobs. After adding:

```yaml
needs: job-one
```

`job-two` became dependent on `job-one` and waited for it to complete before running.

Therefore, the tutorial successfully demonstrated the difference between **workflow, job, step, parallel execution and job dependency**.

---

# 12. YouTube References

The following videos were used as additional learning references for GitHub Actions:

1. **GitHub Actions Step by Step DEMO for Beginners — Automation Step by Step**  
   [Watch on YouTube](https://www.youtube.com/watch?v=ylEy4eLdhFs&utm_source=chatgpt.com)

2. **How to use GitHub Actions | GitHub for Beginners — GitHub**  
   [Watch on YouTube](https://www.youtube.com/watch?v=BQrohJ3PT7I&utm_source=chatgpt.com)

3. **GitHub Actions Certification – Full Course to PASS the Exam — freeCodeCamp.org**  
   [Watch on YouTube](https://www.youtube.com/watch?v=Tz7FsunBbfQ&utm_source=chatgpt.com)

4. **How to set the order of your GitHub Action jobs — Kahan Data Solutions**  
   [Watch on YouTube](https://www.youtube.com/watch?v=JNqButrPjcE&utm_source=chatgpt.com)

5. **GitHub Actions Tutorial: Advanced Concepts You Should Know (Part 1) — KodeKloud**  
   [Watch on YouTube](https://www.youtube.com/watch?v=E2RRxcq_08E&utm_source=chatgpt.com)

6. **GitHub Actions Complete Course | CI/CD, Docker, Kubernetes & DevOps Step by Step**  
   [Watch on YouTube](https://www.youtube.com/watch?v=AT4W9VyNc54&utm_source=chatgpt.com)

These references cover GitHub Actions fundamentals, workflows, jobs, steps and job dependencies. The first video specifically covers creating a repository, creating a YAML workflow, checking workflow results and chaining jobs with `needs`.

---

# 13. Official References

- GitHub Actions — Understanding GitHub Actions  
  [GitHub Actions Documentation](https://docs.github.com/en/actions/get-started/understand-github-actions?utm_source=chatgpt.com)

- GitHub Actions — Workflow Syntax  
  [Workflow Syntax Documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax?utm_source=chatgpt.com)

- GitHub Actions — Using Jobs in a Workflow  
  [Using Jobs in a Workflow](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs?utm_source=chatgpt.com)

- Tutorial Reference  
  [MyTutorial-GitHubAction Wiki](https://github.com/zhamri/MyTutorial-GitHubAction/wiki?utm_source=chatgpt.com)
