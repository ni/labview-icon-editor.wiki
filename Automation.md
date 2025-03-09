# LabVIEW Icon Editor GitHub Actions

## Overview
This wiki page explains how to build, test, and package the LabVIEW Icon Editor using GitHub Actions. By automating repetitive tasks—such as modifying `vi.lib`, toggling `LabVIEW.ini`, and building VI Packages—you can rapidly iterate on changes with minimal overhead. 

## Table of Contents
1. [Introduction](#introduction)
2. [GitHub Actions Overview](#github-actions-overview)
3. [Common Development and Testing Workflows](#development-and-testing)
4. [Setting up a Self-Hosted Runner](#self-hosted-runner)
5. [Using the Actions Locally](#using-the-actions-locally)
6. [Example: Developer Workflow](#example-developer-workflow)

<a name="introduction"></a>
## Introduction
Manually building and testing the Icon Editor is time-consuming. These GitHub Actions automate:

- **Development Mode** enabling (so you can directly edit the source).
- **Unit Test** execution.
- **VI Package** creation for broad testing and distribution.

<a name="github-actions-overview"></a>
## GitHub Actions Overview
| Action                                                             | Description                                                                                                           | Duration         |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- | ---------------- |
| [Build VI Package](actions/workflows/build-vi-package.yml)         | Builds 32-bit/64-bit Packed Project Libraries for LabVIEW 2021 and creates a VI Package artifact.                     | ~15 minutes      |
| [Enable Runner Development Mode](actions/workflows/enable-runner-development-mode.yml) | Updates `vi.lib` and `LabVIEW.ini` to allow source editing.                                                           | ~2 minutes       |
| [Disable Runner Development Mode](actions/workflows/disable-runner-development-mode.yml) | Reverts changes to `vi.lib` and `LabVIEW.ini`.                                                                        | ~2 minutes       |
| [Run Unit Tests](actions/workflows/run-unit-tests.yml)             | Executes unit tests in development mode.                                                                             | ~5 minutes       |

<a name="development-and-testing"></a>
## Common Development and Testing Workflows

### 1. Development Mode
- **Enable Development Mode:** Automates the manual changes to `vi.lib` and `LabVIEW.ini`.  
- **Direct Source Editing:** You can modify the Icon Editor source directly, without having to manually move files or re-configure LabVIEW.

### 2. Testing with VI Packages
- **Build the VI Package:** Generates artifacts for versioned distribution and traceability.  
- **Run Unit Tests:** Ensures that features or bug fixes pass existing test suites.  

<a name="self-hosted-runner"></a>
## Setting up a Self-Hosted Runner

1. **Install PowerShell**  
   [Download the latest PowerShell MSI](https://github.com/PowerShell/PowerShell/releases/latest) and install.
2. **Install Git**  
   [Download Git for Windows](https://github.com/git-for-windows/git/releases/latest) and install.
3. **Restart your system**  
4. **Configure your repository’s runner**  
   - Go to **Settings > Actions > Runners** in your fork.
   - Register your local machine as a self-hosted runner following GitHub’s instructions.
5. **Add Required Variables**  
   In **Settings > Secrets and variables > Actions**:
   
   - **ICON_BUILD_INFO** (JSON format):
     ```json
     {
       "major": 1,
       "minor": 0,
       "patch": 0,
       "buildCounter": 0
     }
     ```
   - **AGENTWORKINGFOLDER** (e.g.):
     ```
     C:\actions-runner\_work\labview-icon-editor\labview-icon-editor
     ```

<a name="using-the-actions-locally"></a>
## Using the Actions Locally

1. **Enable Development Mode**  
   - Run the [Enable Runner Development Mode](actions/workflows/enable-runner-development-mode.yml) workflow manually.
   - If it fails the first time, re-run it.
2. **Run Unit Tests**  
   - Execute the [Run Unit Tests](actions/workflows/run-unit-tests.yml) workflow to confirm your environment is correct.
3. **Build the VI Package**  
   - Run the [Build VI Package](actions/workflows/build-vi-package.yml) to create the VI Package artifact.
4. **Disable Development Mode**  
   - Use the [Disable Runner Development Mode](actions/workflows/disable-runner-development-mode.yml) to revert your environment.

<a name="example-developer-workflow"></a>
## Example: Developer Workflow

1. **Enable Development Mode** to prepare your environment for direct editing.
2. **Modify Source Code** in the Icon Editor (e.g., change UI colors).
3. **Run Unit Tests** to verify no regressions.
4. **Build the VI Package** to produce a distributable artifact.
5. **Disable Development Mode** to restore a normal LabVIEW environment.
6. **Install and Test** the new VI Package to validate changes on a clean setup.

---

**Next Steps**  
- Refer to [README.md](../README.md) for additional information on prerequisites and advanced configuration.
- For issues, open a ticket in our [GitHub Issues](../issues) section.
