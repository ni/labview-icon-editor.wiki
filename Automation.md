# LabVIEW Icon Editor GitHub Actions (Local Setup Guide)

1. [Introduction](#introduction)  
2. [Quickstart](#quickstart)  
3. [Detailed Guide](#detailed-guide)  
   1. [Development vs. Testing](#development-vs-testing)  
   2. [Available GitHub Actions](#available-github-actions)  
   3. [Setting Up a Self-Hosted Runner](#setting-up-a-self-hosted-runner)  
   4. [Running the Actions Locally](#running-the-actions-locally)  
   5. [Example Developer Workflow](#example-developer-workflow)  
4. [Next Steps](#next-steps)

---

<a name="introduction"></a>
## Introduction

This document explains how to automate building, testing, and packaging the **LabVIEW Icon Editor** for **LabVIEW 2021 (32-bit and 64-bit)** on **Windows** using **GitHub Actions**. By hosting these actions **locally** (i.e., on a self-hosted runner), you can:

- **Minimize manual tasks** like editing `vi.lib` or toggling `LabVIEW.ini` settings.  
- **Run builds and tests** consistently across multiple developers or machines.  
- **Produce shareable VI Packages** that track and distribute changes for easy testing.

> **Prerequisites**: See the main repository’s [README.md](../README.md) for required software (LabVIEW 2021, NI Package Manager, etc.) and any additional environment details.

---

<a name="quickstart"></a>
## Quickstart

**For experienced users**, here’s a brief overview:

1. **Install PowerShell & Git**  
   - [PowerShell Latest Release](https://github.com/PowerShell/PowerShell/releases/latest)  
   - [Git for Windows Latest Release](https://github.com/git-for-windows/git/releases/latest)
2. **Restart Windows**  
   - Ensures environment variables are properly set.
3. **Configure a Self-Hosted Runner** in your fork’s **Settings > Actions > Runners**.
4. **Add Required Repository Variables**  

   - In the **GlobalBuildEnv** environment, create a variable named:
     \`\`\`
     ICON_BUILD_INFO
     \`\`\`
   - Use the following JSON **value**:
     \`\`\`json
     {
       "major": 1,
       "minor": 0,
       "patch": 0,
       "buildCounter": 0
     }
     \`\`\`
   - Also add:
     \`\`\`
     AGENTWORKINGFOLDER
     \`\`\`
     with a value of:
     \`\`\`
     C:\actions-runner\_work\labview-icon-editor\labview-icon-editor
     \`\`\`
5. **Enable Development Mode**  
   - Manually run the “Enable Runner Development Mode” workflow.
6. **Run Unit Tests**, then **Build VI Package**  
   - Use the “Run Unit Tests” workflow for basic validation.  
   - Use the “Build VI Package” workflow to produce distributable artifacts.
7. **Disable Development Mode**  
   - Revert your environment with the “Disable Runner Development Mode” workflow.

---

<a name="detailed-guide"></a>
## Detailed Guide

The following sections provide **step-by-step** instructions with more context.

<a name="development-vs-testing"></a>
### 1. Development vs. Testing

#### Development Mode
- **Why?** Editing the Icon Editor source requires special tokens in `LabVIEW.ini` and changes to `vi.lib` for both 32-bit and 64-bit LabVIEW 2021.  
- **Challenge:** Doing this manually is time-consuming—especially if you need to switch between a “clean” environment and a “development” environment frequently.

#### Testing with VI Packages
- **Why?** VI Packages provide a reproducible, traceable way to distribute and test changes across different machines or developers.  
- **Benefit:** Each package build is tied to a specific commit or workflow run, making it easier to correlate reported issues with the code baseline.

**Example QA Flow**  
<img width="345" alt="Icon Editor QA Workflow" src="https://github.com/user-attachments/assets/9c279b4e-7899-4a00-a3fd-c3ba185130b2" />

A [GitHub action run](https://github.com/ni/labview-icon-editor/actions/runs/13741632917) can store the generated VI Package for easy download and review.

---

<a name="available-github-actions"></a>
### 2. Available GitHub Actions

Below are the main workflows you can trigger from your fork. Ensure you meet all prerequisites referenced in the repository’s README.

- **Build VI Package**  
  - Creates 32-bit and 64-bit **Packed Project Libraries** for LabVIEW 2021.  
  - Generates a **VI Package** artifact (~15 minutes).

- **Disable Runner Development Mode**  
  - Reverts changes made to `vi.lib` and `LabVIEW.ini` for both 32-bit and 64-bit.  
  - **Duration**: ~2 minutes.

- **Enable Runner Development Mode**  
  - Updates `vi.lib` and `LabVIEW.ini` to allow source editing in 32-bit and 64-bit.  
  - **Duration**: ~2 minutes.

- **Run Unit Tests**  
  - Executes the unit test suite.  
  - **Requires** development mode enabled first (~5 minutes).

**Actions Menu Example**  
<img width="254" alt="Actions Menu" src="https://github.com/user-attachments/assets/1b17801b-d136-4507-9e76-7b430d26446c" />

---

<a name="setting-up-a-self-hosted-runner"></a>
### 3. Setting Up a Self-Hosted Runner

Follow these steps **only on Windows** (latest version recommended):

1. **Install PowerShell (7.x+)**  
   [Download the MSI Installer](https://github.com/PowerShell/PowerShell/releases/latest)
2. **Install Git**  
   [Download Git for Windows](https://github.com/git-for-windows/git/releases/latest)
3. **Restart Your System**  
   Ensures newly installed software paths are recognized.
4. **Add a New Runner in GitHub**  
   - In your forked repo, go to **Settings > Actions > Runners**.  
   - Click **New self-hosted runner** and follow GitHub’s on-screen instructions.  
   - This typically involves downloading the runner app, configuring a folder, and registering it with your repository.
5. **Set Environment Variables in GlobalBuildEnv**  
   Go to **Settings > Secrets and variables > Actions** and create variables in the **GlobalBuildEnv** environment:

   - **Variable Name** (copy from the code block below):
     \`\`\`
     ICON_BUILD_INFO
     \`\`\`
   - **Value**:
     \`\`\`json
     {
       "major": 1,
       "minor": 0,
       "patch": 0,
       "buildCounter": 0
     }
     \`\`\`

   - **Variable Name**:
     \`\`\`
     AGENTWORKINGFOLDER
     \`\`\`
   - **Value**:
     \`\`\`
     C:\actions-runner\_work\labview-icon-editor\labview-icon-editor
     \`\`\`
6. **Confirm LabVIEW 2021 and NI Package Manager**  
   - Ensure both 32-bit and 64-bit LabVIEW 2021 are installed on this machine.  
   - NI Package Manager must be installed if you plan to build, test, or install packages locally.

---

<a name="running-the-actions-locally"></a>
### 4. Running the Actions Locally

Once your runner is configured, you can manually trigger actions:

1. **Enable Runner Development Mode**  
   - Go to **Actions** in your fork.  
   - Select **Enable Runner Development Mode** and click **Run workflow**.  
   - If it fails on the first try, re-run it.

2. **Run Unit Tests**  
   - With development mode enabled, select **Run Unit Tests**.  
   - This ensures your environment is set up correctly.

3. **Build VI Package**  
   - Next, select **Build VI Package**.  
   - Wait (~15 minutes) for it to compile 32-bit/64-bit code and generate a VI Package artifact.

4. **Disable Runner Development Mode**  
   - Revert your environment to a normal state by running **Disable Runner Development Mode**.  
   - This is critical if you want to test the newly built VI Package in a clean LabVIEW environment.

At this point, you can **download the artifact** from the “Build VI Package” run and install it via NI Package Manager (or another method).

---

<a name="example-developer-workflow"></a>
### 5. Example Developer Workflow

Below is a concise example of how you might **develop, test, package, and then install** a change to the Icon Editor:

1. **Enable Development Mode**  
   - Run the “Enable Runner Development Mode” action to configure LabVIEW for direct source editing.

2. **Modify Icon Editor Source**  
   - For instance, change the UI background from gray to green.

3. **Run Unit Tests**  
   - Ensure your changes haven’t broken existing functionality.

4. **Build VI Package**  
   - Produce a 32-bit/64-bit library and a VI Package artifact.  

5. **Disable Development Mode**  
   - Revert the environment so that LabVIEW is back to a baseline configuration.

6. **Install and Validate**  
   - Download the VI Package artifact from the workflow run.  
   - Install it in your local LabVIEW environment.  
   - Launch LabVIEW to confirm the UI color or other changes.

**Video Demonstration**  
[![Developer Experience Video](https://github.com/user-attachments/assets/97601baa-2c6d-4388-9e9d-7b59df666569)](https://github.com/user-attachments/assets/97601baa-2c6d-4388-9e9d-7b59df666569)

---

<a name="next-steps"></a>
## Next Steps

- **Review the Main [README.md](../README.md) for more details** on environment prerequisites, LabVIEW setup, and other dependencies.  
- **Contribute or Modify Workflows**: Feel free to extend these `.yml` files for additional tasks (e.g., linting, code coverage).  
- **Open Issues**: If you encounter problems or have suggestions, please open a GitHub Issue in the repository.

---

**Last updated:** Month DD, YYYY
