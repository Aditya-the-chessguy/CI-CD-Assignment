# Assignment — From Code to Deployment

Welcome! This assignment will guide you step by step through taking a simple website from your local computer to a live URL using an automated **CI/CD pipeline** built with **GitHub Actions** and **GitHub Pages**.

---

## 1. Assignment Overview

| Detail | Information |
| --- | --- |
| **Assignment Title** | From Code to Deployment |
| **Duration** | 2 days |
| **Expected Actual Effort** | 1.5–2 hours |
| **Mode** | Individual |
| **Required Tools** | Git, GitHub, GitHub Actions, HTML5, CSS3, a code editor (e.g., VS Code), and a web browser |
| **Cloud Account Required** | No (everything runs on GitHub's free tier) |
| **Difficulty Level** | Beginner |

### Learning Objectives

By completing this assignment, you will practice the fundamentals of:

1. Git and GitHub.
2. Forking a GitHub repository.
3. Creating branches and writing clear commits.
4. GitHub Actions.
5. Continuous Integration (CI).
6. Continuous Deployment (CD).
7. Automated website validation.
8. Debugging pipeline failures using logs.
9. Deploying a static site with GitHub Pages.
10. Rolling back changes safely using `git revert`.
11. Submitting work through Pull Requests and code review.

### Repository Structure

```text
CI-CD-Assignment/
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md   # Template used when you submit your PR
├── starter-project/
│   ├── index.html                 # Starter HTML file with placeholders
│   └── style.css                  # Starter CSS file with responsive styling
├── .gitignore                     # Files Git should ignore
└── README.md                      # This assignment guide
```

> **Note:** There is intentionally **no** `.github/workflows/deploy.yml` file in this starter repository. You will create it yourself as part of this assignment.

---

## 2. Problem Statement

Develop a simple static personal introduction website and implement an automated **CI/CD pipeline** that validates your website and deploys it to **GitHub Pages**.

Your pipeline must:

- Run automatically whenever code is pushed to GitHub.
- Verify that the website passes basic automated checks (**CI validation**).
- Automatically publish the website to GitHub Pages **only** when all checks pass and the change is on the `main` branch (**CD deployment**).
- Block deployment whenever a validation check fails.

You will also intentionally break one check, inspect the logs to find the error, fix it, and demonstrate a safe rollback using `git revert`.

---

## 3. Understanding CI/CD

Before writing any code, here are the core concepts you will use—explained with simple, practical examples.

- **Continuous Integration (CI):** The practice of automatically checking code every time someone pushes a change. *Example:* Every time you push your website, an automated check confirms that `index.html` exists, is not empty, and contains a `<title>` tag.
- **Continuous Deployment (CD):** The practice of automatically releasing verified code to users without manual copying or uploading. *Example:* Once your CI checks pass on the `main` branch, your website is automatically published to GitHub Pages.
- **Pipeline:** The end-to-end automated sequence of checks and deployments triggered by a code change.

```text
Push Code to GitHub
        │
        ▼
  [CI: Validate]  ──(fails)──►  Pipeline stops (NOT deployed)
        │
     (passes & branch is main)
        ▼
   [CD: Deploy]   ───────────►  Live Website on GitHub Pages
```

- **GitHub Actions:** GitHub's built-in automation tool that runs pipelines directly inside your repository.
- **GitHub Actions Workflow:** A YAML configuration file stored inside `.github/workflows/` that defines *when* your automation runs and *what* it does.
- **GitHub Actions Job:** A named group of tasks inside a workflow (for example, a `validate` job for CI and a `deploy` job for CD).
- **Step:** A single task inside a job, such as checking out your code or running a validation command.
- **GitHub Actions Runner:** A temporary virtual machine managed by GitHub that actually executes your job's steps (for example, `ubuntu-latest`) and is destroyed when the job finishes.
- **GitHub Pages:** A free hosting service built into GitHub that serves static HTML/CSS/JS websites directly from a repository at a URL like `https://<your-username>.github.io/CI-CD-Assignment/`.

> **Key Distinction:** **CI** answers *"Is this change valid and safe?"* **CD** answers *"Now that it passed on `main`, let's publish it live."*

---

## 4. GitHub Workflow

### Original Repository vs. Fork

You do not have permission to push directly to the original assignment repository. Instead, you work in your own **fork**.

| Term | Meaning | URL |
| --- | --- | --- |
| **Original (upstream) repository** | The shared assignment repository maintained by your mentor. Its `main` branch is protected. | `https://github.com/rohit-bp/CI-CD-Assignment.git` |
| **Fork (`origin`)** | Your own personal copy of the repository under your GitHub account. You have full control here—you edit code, run Actions, and deploy GitHub Pages from your fork. | `https://github.com/<your-username>/CI-CD-Assignment.git` |

### Step-by-Step Git Workflow

Follow these steps in order. Replace `<your-username>` with your actual GitHub username.

#### Step 1: Open the original repository

Visit:

```text
https://github.com/rohit-bp/CI-CD-Assignment
```

#### Step 2: Fork the repository

Click the **Fork** button in the top-right corner of the page and create the fork under your personal GitHub account. Keep the default repository name (`CI-CD-Assignment`).

#### Step 3: Clone your fork to your local machine

**Cloning** downloads a copy of your fork so you can edit files on your computer. Open a terminal (PowerShell, Command Prompt, Git Bash, or macOS/Linux Terminal) and run:

```bash
git clone https://github.com/<your-username>/CI-CD-Assignment.git
cd CI-CD-Assignment
```

*(Optional but good practice)* Add the original repository as a remote named `upstream` so you can reference it later:

```bash
git remote add upstream https://github.com/rohit-bp/CI-CD-Assignment.git
git remote -v
```

`origin` points to **your fork**; `upstream` points to the **original assignment repository**.

#### Step 4: Create a feature branch

A **branch** lets you work on changes safely without altering `main` right away. Create and switch to a new branch using `-b`:

```bash
git checkout -b feature/my-cicd-website
```

#### Step 5: Build your website

Edit the files inside `starter-project/` to create your personal introduction website (details in [Section 5](#5-website-development)).

#### Step 6: Implement the GitHub Actions workflow

Create `.github/workflows/deploy.yml` following the requirements in [Section 6](#6-github-actions-implementation).

#### Step 7: Commit and push your changes

Check which files you modified, stage them, record a **commit** (a saved snapshot with a message `-m`), and **push** your branch to your fork (`-u` links your local branch to the remote branch on `origin`):

```bash
git status
git add .
git commit -m "feat: add personal website and CI/CD workflow"
git push -u origin feature/my-cicd-website
```

If you enabled GitHub Actions on your fork, check the **Actions** tab right now: your validation job should run, and your deployment job should be **skipped** because you pushed to a feature branch, not `main`.

#### Step 8: Merge your feature branch into your fork's `main` branch

Once your changes are ready and validated, switch back to `main`, make sure it is up to date, **merge** your feature branch, and push to `main`:

```bash
git checkout main
git pull origin main
git merge feature/my-cicd-website
git push origin main
```

*(Alternative: You may also open a Pull Request inside your own fork from `feature/my-cicd-website` to `main`, merge it on GitHub, and then run `git checkout main` followed by `git pull origin main` locally.)*

#### Step 9: Verify the deployment from your fork

1. Open the **Actions** tab in your fork and confirm both **validation** and **deployment** succeeded.
2. Open your live GitHub Pages URL (typically `https://<your-username>.github.io/CI-CD-Assignment/`).

#### Step 10: Submit a Pull Request to the original repository

After completing the failure debugging ([Section 7](#7-understanding-pipeline-failure)) and rollback demonstration ([Section 8](#8-rollback-demonstration)), create a Pull Request from **your fork's `main` branch** into **`rohit-bp/CI-CD-Assignment` → `main`**. See [Section 10](#10-submission-instructions) for exact steps.

---

## 5. Website Development

The `starter-project/` folder gives you a clean, responsive HTML5 and CSS3 template with no external frameworks, no JavaScript, and no build tools.

```text
starter-project/
├── index.html
└── style.css
```

### Minimum Expected Content

Update `starter-project/index.html` and `starter-project/style.css` so your website displays:

1. **Your full name** (and update the `<title>` element inside `<head>`).
2. **A short introduction** (1–2 sentences about who you are).
3. **Skills or technologies** you know or are learning.
4. **A short personal or professional description** (in the "About Me" section).
5. **An application version** (for example, `v1.0.0`—you will update this when testing rollback).

### How to Edit and Preview

1. Open `starter-project/index.html` in your code editor and replace every `[placeholder]` and `TODO` comment with your own details.
2. Customize `starter-project/style.css` (colors, spacing, fonts, or layout) to make the site your own.
3. To preview locally, double-click `starter-project/index.html` (or right-click → **Open with** your web browser). Refresh the browser after saving changes.

> **Important path note:** Keep your website files inside the `starter-project/` folder. That means your HTML file is at `starter-project/index.html`, and your GitHub Actions workflow must validate and upload `./starter-project`.

---

## 6. GitHub Actions Implementation

### Expected Workflow Location

Create the following file in your fork:

```text
.github/workflows/deploy.yml
```

*(Note: GitHub only discovers workflow files placed inside the `.github/workflows/` directory with a `.yml` or `.yaml` extension.)*

### Step A: Prepare Your Fork's GitHub Settings

Before your workflow can run and publish your site, check these two settings in **your fork** (not the original repository):

1. **Enable GitHub Actions:**
   - Open your fork on GitHub → click the **Actions** tab.
   - Because this is a forked repository, GitHub disables workflows by default. If prompted, click **"I understand my workflows, go ahead and enable them"**.
2. **Configure GitHub Pages to use GitHub Actions:**
   - Go to **Settings** → **Pages**.
   - Under **Build and deployment** → **Source**, select **GitHub Actions**.

*(No cloud account, credit card, or external hosting service is required.)*

### Step B: Key Workflow Concepts Explained

As you write `.github/workflows/deploy.yml`, you will use each of these building blocks:

| Key / Concept | Purpose |
| --- | --- |
| `name:` | A human-readable name for your workflow shown in the **Actions** tab (e.g., `Validate and Deploy Website`). |
| `on:` (Trigger events) | Defines *what* starts the workflow. |
| `push:` | Runs the workflow automatically whenever commits are pushed to GitHub. |
| `branches:` (Branch filters) | Lets you restrict a trigger to specific branches. To test CI on your feature branch while deploying only from `main`, trigger `on: push` for all branches and restrict only the `deploy` job with a condition (`if:`). |
| `jobs:` | Splits the workflow into separate jobs. Use **two jobs**: one for CI validation (e.g., `validate`) and one for CD deployment (e.g., `deploy`). |
| `runs-on:` | Selects the runner operating system (e.g., `ubuntu-latest`). |
| `steps:` | Ordered list of tasks inside a job. Each step either calls a reusable action (`uses:`) or executes shell commands (`run:`). |
| Validation commands | Shell commands inside `run:` that inspect `starter-project/index.html` and exit with a non-zero status (`exit 1`) if a check fails. |
| `needs:` (Job dependency) | Prevents one job from starting until another succeeds (e.g., `needs: validate` on the `deploy` job). |
| `if:` (Conditional execution) | Controls whether a job runs based on a condition—for example, `if: github.ref == 'refs/heads/main'` ensures deployment only runs on `main`. |
| `permissions:` | Grants GitHub's built-in `GITHUB_TOKEN` only the minimum permissions needed (principle of least privilege). |
| Deployment actions | Official GitHub actions that package and publish your static site to GitHub Pages. |

### Understanding Permissions for GitHub Pages

For security, give your workflow (or your `deploy` job) **explicit, minimal permissions**:

- `contents: read` — allows the workflow to read/check out your repository files.
- `pages: write` — allows the workflow to deploy to GitHub Pages.
- `id-token: write` — allows GitHub to verify the deployment's identity via an OIDC token (required by `actions/deploy-pages`).

### Expected Pipeline Sequence

Your workflow must follow this exact flow:

1. **Trigger:** Runs automatically on `push`.
2. **Job 1 — CI Validation (`validate`):**
   - Checks out the repository code (`actions/checkout@v4`).
   - **Check 1:** Verify `starter-project/index.html` exists.
   - **Check 2:** Verify `starter-project/index.html` is not empty.
   - **Check 3:** Verify `starter-project/index.html` contains an HTML `<title>` element.
   - Print a clear message for each check and **fail the job** (`exit 1`) if any check fails.
3. **Job 2 — CD Deployment (`deploy`):**
   - Depends on `validate` (`needs: validate`).
   - Runs **only** when the push is to the `main` branch (`if: github.ref == 'refs/heads/main'`).
   - Never runs if `validate` fails.
   - Configures the GitHub Pages environment:
     ```yaml
     environment:
       name: github-pages
       url: ${{ steps.deployment.outputs.page_url }}
     ```
   - Uses GitHub's official Pages actions in order:
     1. `actions/configure-pages@v5` — prepares Pages settings.
     2. `actions/upload-pages-artifact@v3` — packages the `./starter-project` folder as a Pages artifact.
     3. `actions/deploy-pages@v4` (with `id: deployment`) — publishes the artifact to GitHub Pages.

### Hints (Write the Full YAML Yourself)

Do not copy a completed pipeline—write `.github/workflows/deploy.yml` yourself using these small shell hints for the three CI checks:

- **File exists?** In bash, `[ -f "path/to/file" ]` tests if a regular file exists.
- **File is not empty?** In bash, `[ -s "path/to/file" ]` tests if a file exists and has size greater than zero bytes.
- **Contains `<title>`?** In bash, `grep -qi "<title>.*</title>" "path/to/file"` searches case-insensitively (`-i`) and quietly (`-q`).
- **Fail the step on error:** Use `echo "Error: ..."` followed by `exit 1` when a condition is false.
- **Prevent overlapping deployments (optional best practice):** Look up GitHub Actions `concurrency:` with a group named `"pages"`.

> **Validation Checklist:** Before moving on, double-check that pushing a broken `index.html` fails `validate` and **skips** `deploy`.

### Troubleshooting Common Issues

| Problem | Likely Cause & Fix |
| --- | --- |
| Workflow does not appear or run in your fork | Go to the **Actions** tab and click the button to enable workflows on your fork. Make sure the file is saved at `.github/workflows/deploy.yml`. |
| Deployment fails with `403` or permission error | Ensure `pages: write`, `id-token: write`, and `contents: read` are set under `permissions:`. Also check **Settings → Actions → General → Workflow permissions** and confirm Actions is enabled for the repository. |
| Deployment fails saying Pages is not configured | Go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions** (not "Deploy from a branch"). |
| Live site shows a 404 or blank page | Verify `actions/upload-pages-artifact@v3` uses `path: './starter-project'` (the folder containing `index.html`), not `.` unless you have a root `index.html`. |
| `<title>` validation fails even though the tag exists | Check that `<title>` and `</title>` are on the same line, or adjust your `grep` pattern to match your markup. |
| Deployment runs on feature branches | Make sure your `deploy` job includes `if: github.ref == 'refs/heads/main'` and `needs: validate`. |
| YAML syntax error | YAML is sensitive to indentation—use **2 spaces** per level, never tabs. |

---

## 7. Understanding Pipeline Failure

A real CI/CD pipeline is only useful if it **catches mistakes before users see them**. In this section, you will intentionally trigger a failure and practice debugging it like a DevOps engineer.

### Exercise: Break, Inspect, Fix, Verify

1. Open `starter-project/index.html` on your `main` branch and **intentionally introduce one validation failure**—for example, temporarily delete the `<title>...</title>` line.
2. Commit and push the broken change:
   ```bash
   git add starter-project/index.html
   git commit -m "test: intentionally remove title to test CI validation"
   git push origin main
   ```
3. Open the **Actions** tab in your fork.
4. Find the **failed workflow run** (it will have a red **X** icon).
5. Click the run, then open the failed job (`validate`).
6. Expand the failed step and **read the logs** carefully. Confirm that the `deploy` job was **skipped** and your live website was **not** overwritten.
7. Take a **screenshot of the failed pipeline** (make sure the error message in the logs and the red failure status are readable).
8. Fix the issue by restoring the `<title>...</title>` tag in `starter-project/index.html`.
9. Commit and push the fix:
   ```bash
   git add starter-project/index.html
   git commit -m "fix: restore title element in index.html"
   git push origin main
   ```
   Verify in the **Actions** tab that both `validate` and `deploy` turn green!

### Why Reading Logs Matters in DevOps

In real engineering teams, deployments run dozens or hundreds of times a day. When a pipeline fails, the error message in the logs tells you **which step broke, why it broke, and how to fix it**—without guessing or manually poking production servers. Checking logs first is one of the most valuable habits you can build as an engineer.

---

## 8. Rollback Demonstration

Sometimes a change passes validation and deploys, but you later discover it shouldn't be live. In this section, you will practice a safe **rollback** using `git revert`.

### What Does `git revert` Do?

`git revert <commit-hash>` creates a **brand-new commit** that applies the exact opposite of an earlier commit. It safely restores the previous version of your files **while preserving the complete Git history**—which is why teams use `git revert` on shared branches like `main`.

### Step-by-Step Rollback Exercise

1. Confirm your initial website version (e.g., `v1.0.0`) is deployed and live on GitHub Pages.
2. Make a visible change in `starter-project/index.html`—for example, update the application version from `v1.0.0` to `v1.1.0` and change a short line of text.
3. Commit and push the change to `main`:
   ```bash
   git add starter-project/index.html
   git commit -m "feat: update website to v1.1.0"
   git push origin main
   ```
4. Wait for GitHub Actions to finish, then refresh your live GitHub Pages URL to **confirm `v1.1.0` is live**.
5. Find the commit hash of the `v1.1.0` change:
   ```bash
   git log --oneline -n 5
   ```
   Copy the short hash (the 7-character code at the start of the line, e.g., `a1b2c3d`).
6. Revert that commit:
   ```bash
   git revert <commit-hash>
   git push origin main
   ```
   *(If an editor opens asking for a commit message, save and close it to accept the default message. You can also inspect the history with `git log --oneline -n 5` to confirm a new `Revert "..."` commit was added.)*
7. Open the **Actions** tab and wait for the pipeline to deploy the revert commit.
8. Refresh your live GitHub Pages URL and verify that your **previous version (`v1.0.0`) is live again**.

Capture evidence of this rollback (for example, a screenshot of `git log --oneline -n 5` showing the revert commit, along with confirmation that the Actions run succeeded and the old version is live).

---

## 9. Expected Deliverables

Before submitting, make sure you have all of the following:

1. **Your GitHub fork repository URL** (`https://github.com/<your-username>/CI-CD-Assignment`).
2. **Your live GitHub Pages website URL** (`https://<your-username>.github.io/CI-CD-Assignment/`).
3. **Screenshot of a successful pipeline execution** (both `validate` and `deploy` passing).
4. **Screenshot of a failed pipeline execution** (showing the failed validation step, readable log output, and skipped deployment).
5. **Screenshot of a successful deployment** (the deployment step/job and your live website URL).
6. **A short README update explaining your pipeline** (add a section at the bottom of your fork's `README.md` describing how your workflow triggers, validates, and deploys your site).
7. **Evidence of rollback** (revert commit hash / screenshot of `git log` and confirmed re-deployment).
8. **Five-minute individual demonstration** (see [Section 11](#11-five-minute-demonstration)).

> **Screenshot tip:** Make sure every screenshot is clear, readable, and shows actual GitHub Actions executions (workflow name, job names, status icons, and relevant logs or URLs). You can upload screenshots directly inside the Pull Request description box by dragging and dropping them.

---

## 10. Submission Instructions

Submit your assignment through a **Pull Request**:

- **Source:** Your fork's `main` branch (`<your-username>/CI-CD-Assignment` → `main`)
- **Destination:** Original repository's `main` branch (`rohit-bp/CI-CD-Assignment` → `main`)

### How to Create the Pull Request

1. Open your fork on GitHub: `https://github.com/<your-username>/CI-CD-Assignment`.
2. Click **Contribute** → **Open pull request** (or go to the **Pull requests** tab on `rohit-bp/CI-CD-Assignment` and click **New pull request** → **compare across forks**).
3. Verify the branches:
   - **base repository:** `rohit-bp/CI-CD-Assignment` | **base:** `main`
   - **head repository:** `<your-username>/CI-CD-Assignment` | **compare:** `main`
4. The Pull Request template (`.github/PULL_REQUEST_TEMPLATE.md`) will load automatically. Complete every field, check off each item, and attach your screenshots/evidence.
5. Click **Create pull request**.

> **Important:** Do **not** submit your work through a Google Drive link or email. All source code, workflow files, screenshots/links, and documentation must be available through your fork and Pull Request.

---

## 11. Five-Minute Demonstration

You will present your work individually in a short 5-minute walkthrough using this structure:

| Time | Demonstration |
| --- | --- |
| 1 minute | Show the website and repository |
| 1 minute | Explain the GitHub Actions workflow |
| 1 minute | Show successful and failed pipeline executions |
| 1 minute | Demonstrate rollback |
| 1 minute | Explain what you learned |

**Preparation tips:**

- Keep your fork, Actions tab, live GitHub Pages site, and terminal open before you start.
- Be ready to explain in your own words how `needs:` and `if:` prevent broken code from being deployed.
- Keep it concise—focus on what you actually built and observed.

---

## 12. Evaluation Criteria

Your assignment will be evaluated out of **100 marks**:

| Evaluation Area | Marks | What Is Expected |
| --- | ---: | --- |
| **Website implementation** | 10 | Clean, personalized website in `starter-project/` with name, introduction, skills, description, and visible application version. |
| **Git and GitHub workflow** | 15 | Proper fork, feature branch, meaningful commits, merge to fork's `main`, complete PR using the template, and updated README explanation. |
| **CI validation implementation** | 25 | Working `.github/workflows/deploy.yml` that triggers on push and verifies `index.html` exists, is non-empty, and contains a `<title>` element—failing when any check fails. |
| **Automated deployment** | 20 | Official GitHub Pages actions configured with minimal secure `permissions:`, depends on `validate` (`needs:`), runs only on `main`, and deploys a working live URL. |
| **Failure debugging** | 15 | Intentional validation failure introduced, inspected in logs (with readable screenshot), confirmed deployment was blocked, and issue fixed cleanly. |
| **Rollback demonstration** | 10 | Visible version change deployed, reverted using `git revert` (preserving history), pushed, and verified that the previous version is live again. |
| **Understanding during demonstration** | 5 | Clear, confident 5-minute explanation of the pipeline, failure, rollback, and key takeaways. |
| **Total** | **100** | |

---

Good luck—have fun watching your code go from your machine to a live website automatically!
