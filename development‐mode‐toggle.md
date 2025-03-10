# Development Mode Toggle V1

This document explains how to use and customize the **Development Mode Toggle V1** workflow, which lets you enable or disable a “development mode” on a self-hosted GitHub Actions runner. It is particularly aimed at developers contributing to NI’s (National Instruments) LabVIEW-based open-source projects.

## 1. Overview

### What Is “Development Mode”?
In LabVIEW-centric projects, “development mode” usually refers to a runner state that enables additional debugging or specialized project setup. For instance, you might configure environment variables to point to certain LabVIEW toolkits or libraries, or install dependencies that aren’t needed for a standard production build. Turning “dev mode” on/off allows you to toggle these specialized settings quickly.

### Purpose of This Workflow
- Makes it easy for collaborators to set a **self-hosted runner** (their own machine or a shared one) to a special “development” state without manually toggling environment variables or editing configurations.
- Can be triggered manually (via `workflow_dispatch`) or from other workflows (via `workflow_call`).
- Lets you quickly switch back to a **testable** state when you’re done coding so you can run LabVIEW tests or build the final VI package.
- Allows collaborators to **experiment with or update the order of operations** in the underlying PowerShell scripts on their own fork, then propose those changes via pull requests.

**Note**: Contributors who fork this repository can keep their local copy of `.github/workflows/toggle-dev-mode.yml` and its associated PowerShell scripts up to date by frequently pulling changes from the upstream repository. Likewise, if they make improvements to the scripts in their fork, they can open a pull request to merge those improvements back upstream.

## 2. Usage

You do **not** need to copy/paste the entire workflow snippet here, as it’s already in your repo (“Development mode toggle V1”). Instead, here is a conceptual usage overview:

1. **Triggering Manually**
   - Go to the “Actions” tab on your (or your fork’s) GitHub repository.
   - Select the **“Toggle Development Mode V1”** workflow.
   - Click “Run workflow” and choose either `enable` or `disable` from the dropdown.
   - This will execute the PowerShell scripts (`Set_Development_Mode.ps1` or `RevertDevelopmentMode.ps1`) on the **target self-hosted runner** (your personal machine or a shared machine).

2. **Important Note for Testing**
   - If your system is set to dev mode (`enable`), certain LabVIEW tests or final build steps may fail or be unavailable.
   - **Once you finish coding** or making changes, **switch back** (`disable`) to a normal testable state to run standard LabVIEW tests or final packaging tasks.

3. **Triggering from Another Workflow**
   - Use a `workflow_call` reference (detailed examples below).
   - Pass the input parameter `mode` set to `enable` or `disable`.
   - The runner that calls it will be the one switched into (or out of) dev mode.

## 3. Examples: Calling This Workflow

Below are **three** detailed ways to invoke this workflow. Each approach sets `mode` to either `enable` or `disable`.

### 3.1 Call from Another Workflow in the Same Repository

If you have another workflow file (e.g., `my-other-workflow.yml`) in the same repo, you can reference “Development mode toggle V1” by its local path:

    # my-other-workflow.yml
    name: "My Other Workflow"

    on:
      workflow_dispatch:

    jobs:
      call-dev-mode:
        runs-on: [self-hosted, iconeditor]
        steps:
          - name: Invoke Dev Mode Toggle (enable)
            uses: ./.github/workflows/toggle-dev-mode.yml
            with:
              mode: enable

1. `uses: ./.github/workflows/toggle-dev-mode.yml` – Tells GitHub to run a local reusable workflow found in your repo.
2. `with:` – Passes inputs to that workflow. Here, `mode: enable`.

### 3.2 Call from Another Repository (Direct GitHub Reference)

If you store “Development mode toggle V1” in a separate public repo, you can reference it by the GitHub org/repo and the specific path/branch:

    name: "Cross-Repo Dev Mode Toggle"

    on:
      workflow_dispatch:

    jobs:
      remote-dev-mode:
        runs-on: [self-hosted, iconeditor]
        steps:
          - name: Use remote Dev Mode Toggle
            uses: <owner>/<repo>/.github/workflows/toggle-dev-mode.yml@main
            with:
              mode: disable

1. Replace `<owner>/<repo>` with the actual GitHub account and repository name (for example, `ni/my-shared-workflows`).
2. The suffix `@main` indicates which branch/ref to fetch. You can also use a tag or commit SHA.
3. Inputs like `mode` are passed the same way.

### 3.3 Call from a Fork

If a collaborator forked your original repo, they might keep the workflow in their own fork. They can reference that fork directly:

    name: "Forked Dev Mode Example"

    on:
      workflow_dispatch:

    jobs:
      forked-workflow-call:
        runs-on: [self-hosted, iconeditor]
        steps:
          - name: Call Dev Mode Toggle from My Fork
            uses: <your-fork>/<repo>/.github/workflows/toggle-dev-mode.yml@my-feature-branch
            with:
              mode: enable

Here, you might see something like `githubuser/labview-icon-editor-fork/.github/workflows/toggle-dev-mode.yml@feature-xyz`. Again, you pass the `mode` input as needed. Whenever upstream changes are made to the scripts, the fork owner can **pull** to update their local `.github/workflows/toggle-dev-mode.yml` file.

---

## 4. Customization

All “dev mode” logic resides in two PowerShell scripts:

- **`Set_Development_Mode.ps1`** – Called when mode is `enable`.
- **`RevertDevelopmentMode.ps1`** – Called when mode is `disable`.

These scripts currently do things like update environment variables, configure LabVIEW paths, or install certain dependencies. **To change** how “dev mode” behaves (e.g., which toolkits to load or the order of operations performed), **edit those scripts** directly. For example:

    # Inside Set_Development_Mode.ps1
    Set-Item -Path 'Env:EXAMPLE_VAR' -Value 'Dev-Mode-Enabled'

### Pull Requests with Script Updates
Collaborators are free to:
1. **Modify** `Set_Development_Mode.ps1` or `RevertDevelopmentMode.ps1` on their forks.
2. **Enable dev mode** on their self-hosted runner (via their fork), capturing the GitHub Actions logs as proof that their changes worked as intended.
3. **Open a Pull Request** to merge these script changes back into the upstream repository, referencing the successful action logs as additional evidence.

Keep in mind:
- **LabVIEW 2021 SP1** (32-bit and/or 64-bit) must be installed on your runner.
- If your dev mode changes should propagate to all contributors, push them to the upstream repo; collaborators can then pull them into their forks.

---

## 5. Troubleshooting

1. **Runner Must Have Necessary Environment**
   - The readme outlines that LabVIEW 2021 SP1 (32-bit & 64-bit) is required.
   - Make sure your self-hosted runner has those dependencies installed.

2. **Permission & Label Requirements**
   - The workflow `runs-on: [self-hosted, iconeditor]` means your runner must have both `self-hosted` and `iconeditor` labels. If you have no runner with those labels, the workflow can’t run.

3. **Common Errors**
   - **PowerShell parse errors**: Ensure your scripts are valid PowerShell syntax (no leftover Bash style `if [ ... ]`).
   - **Missing environment variables**: Double-check that the scripts set or reference variables consistently.

4. **Additional Resources**
   - Refer to your README.md for details on setting up your runner (LabVIEW requirements, etc.).
   - GitHub Docs: https://docs.github.com/en/actions/using-workflows/reusing-workflows#calling-a-reusable-workflow

---

## 6. Consultation & Iteration

Below is a sample Q&A where an “expert GitHub maintainer” (role-play) reviews this workflow and answers common questions.

### Q1: Do we need any special runner labels for this workflow?
**A (Maintainer)**:
Yes, the workflow `runs-on: [self-hosted, iconeditor]` means your runner must have both the `self-hosted` and `iconeditor` labels. Ensure your runner is registered with those labels in GitHub.

### Q2: Where do we store secrets or environment variables that the scripts need?
**A (Maintainer)**:
If your dev-mode scripts reference secrets, place them in your repository or organization secrets. Then pass them to the scripts as environment variables or as inputs. For instance:

    env:
      MY_SECRET: ${{ secrets.MY_SECRET }}

Just be sure never to echo secrets in logs.

### Q3: Which runner environment is best for LabVIEW?
**A (Maintainer)**:
Typically a Windows runner with LabVIEW 2021 SP1 (32-bit and 64-bit) installed. Some tasks might work on other versions of Windows + LabVIEW, but 2021 SP1 is verified as stable.

### Q4: How do we handle version updates to this workflow?
**A (Maintainer)**:
If you want to add new dev-mode features or bug fixes, commit those changes to `toggle-dev-mode.yml` and the PowerShell scripts. Any referencing workflows that pin a commit SHA or version tag must be updated if you want the new features. Fork owners also need to pull from upstream to stay in sync.

### Q5: Does the naming convention “Development mode toggle V1” follow best practices?
**A (Maintainer)**:
Yes, that’s fine for an internal or early public release. If you plan multiple major changes, consider versioning (e.g., `V2`, `V3`) for clarity.
