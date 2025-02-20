1. <a href="#intro">Introduction</a>
1. <a href="#contributionrequirements">Contribution requirements</a>
1. <a href="#contributionprocess">Contribution process</a>
1. <a href="#reviewprocess">Review process</a>
1. <a href="#contributionpracticalexample">Contribution practical examples</a>

<a name="intro" />

## Introduction
In progress

<a name="contributionrequirements" />

## Contribution requirements
A signed Contributors License Agreement is necessary in order to accept pull requests from contributors. See the [following link](https://cla.developers.google.com/about/google-individual) on information on Contributors License Agreements. NI will reach out to individual contributors when they submit a pull request.

<a name="contributionprocess" />

## Contribution process

Steps below outline the step-by- step process to contribute to the icon editor. 

## 1 - Get assigned to the feature or bugfix you want to work on

We need to assign contributors to issues, because assigning someone to an issue triggers a GitHub action that creates the feature branch. 

Look for an issue labeled as [Workflow: Open to contribution](https://github.com/ni/labview-icon-editor/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22Workflow%3A%20Open%20to%20contribution%22) and comment on the issue for you to be assigned to it. 

Multiple people can be assigned to the same GitHub issue, and we will accept pull requests on the order we receive them.

**Having a feature branch available and getting assigned to the Github Issue is the first gate into getting your code submission into the shipping version of the Icon Editor for next LabVIEW release.**

## 2 - Bring the feature branch from upstream to origin

Upstream refers to the original repo, and origin refers to your personal copy of the repo or fork. [See the following link](https://stackoverflow.com/questions/9257533/what-is-the-difference-between-origin-and-upstream-on-github) with additional information about the difference between upstream and origin.

### 2.1 - Add upstream (only execute if you havent added the upstream yet)

Copy and paste the following git command on your git terminal.

   ```bach
   git remote add upstream https://github.com/ni/labview-icon-editor
   ```

### 2.2 - Checkout feature branch

Checkout the feature branch for the GitHub issue you selected. 

### 2.3 - Push feature branch to origin

On your git client, right click the feature branch,  and select **"push *feature-branch* to origin"**

### 2.4 - Create a new branch from feature branch

While you have the feature branch from your fork checked out, create a new branch. Add a suffix with your name on it. (e.g. if feature branch is **origin/feature/12-cleanup-actor-vi**, and your name is **Robert**, then your branch would be **origin/feature/12-cleanup-actor-vi-robert**)

## 3 - Ensure project can be built and tested
Below are the 2 checks that ensures that your version of the source can be built and tested and are the same ones that NI will perform on their infrastructure in order to approve your pull request once you are done.

Configure your system in order to be able to [edit the source](https://github.com/ni/labview-icon-editor#manual-process).

There are powershell scripts that automate portions of this process, make sure that you install the latest G-CLI from VIPM, and apply run the following powershell script to install the dependencies necessary for the automation layer:

   ```bach
.\Applyvipc.ps1 -MinimumSupportedLVVersion "2021" -SupportedBitness "64" -RelativePath "C:\labview-icon-editor" -VIPCPath "Tooling\deployment\Dependencies.vipc" -VIP_LVVersion "2021"
   ```

After applying the dependencies, you can use the following powershell script to configure your system to edit the source

   ```bach
   .\Set_Development_Mode.ps1 -RelativePath "C:\labview-icon-editor"
   ```

   Script from below will revert development mode if you ever need it:

   ```bach
   .\RevertDevelopmentMode.ps1 -RelativePath "C:\labview-icon-editor"
   ```

### 3.1 Run unit tests
Run the unit tests manually by executing *Tooling/Run all tests.vi*

If you want to do it automated, run the following powershell script after inspecting it:

   ```bach
   .\RunUnitTests.ps1 -MinimumSupportedLVVersion "2021" -SupportedBitness "64" -RelativePath "C:\labview-icon-editor"
   ```

### 3.2 Build the icon editor PPL
Run the icon editor build specification manually, or run the following PowerShell script:

   ```bach
.\Build_lvlibp.ps1 -MinimumSupportedLVVersion "2021" -SupportedBitness "64" -RelativePath "C:\labview-icon-editor"
   ```

### NOTE: Setting system into dev mode, running unit tests, building the PPL, and packaging it can be done with this single script:

   ```bach
.\Build.ps1 -RelativePath "C:\labview-icon-editor" -AbsolutePathScripts "C:\labview-icon-editor\pipeline\scripts"
   ```

You need to have LabVIEW 2021 32 and 64 bits installed, as well as installing G-CLI for both 32 and 64 bit versions.

## 4 - Finish the feature

Having finished the previous steps, you now know you are working from a known good system.

## 5 - Submit a pull request

Create a pull request, and select the template that best fits your case.

<a name="reviewprocess" />

## 6 - Pull request review process
The review process has 2 parts or "gates". The first gate is the "Feature Gate", which runs only the unit tests that were available at the time that the feature branch was created, plus any new unit tests that want to be introduced. 

The second gate is the "Develop Gate", which will run the latest unit tests from the develop branch plus any new unit tests that you may have introduced.

All tasks from below are made on NI infrastructure when you submit a pull request:

## 6.1 - Feature Gate
The feature gate is the gate that your pull request would need to pass to be merged into NIs feature branch.

### 6.1.0 - Check #1 : Signed CLA
Ensures that the contributor(s) have a signed CLA. If not, NI will reach out to have this sorted out in order to continue to the next gate.

### 6.1.1 - Check #2 - : Run current unit tests
Runs a series of PowerShell scripts using G-CLI that execute the unit tests contained on the unit tests folder. If you have a unit test you want to add, add it to this folder. *Note: If someone else introduced a unit test into develop, this unit test will not be executed at this check.*

### 6.1.2 - Check #3 : Build current PPLs 
Runs a series of PowerShell scripts using G-CLI that applies the VIPC, set the LabVIEW token, and build the ppls. This for both 32 and 64 bit versions.

### 6.1.3 - Check #4 : Build VI Package
Runs a series of PowerShell scripts using G-CLI that builds a VI Package

### 6.1.4 - Check #5 : First reviewer
Once check #4 is completed, an approver will be assigned by NI. After resolving any review comments from the NI-assigned approver, this check will be considered passed, and this would move you to the develop gate.

## 6.2  Develop Gate
The  difference between this gate and the feature gate, is that this gate may have unit tests from other contributors that have not been executed on the code from this pull request. 

If any of the new unit tests fail, your pull request will be stopped at this gate. In order to avoid this, it is recommended to synch your fork so you have the latest unit tests from develop, merge develop into your feature branch, and running the unit tests locally before submitting a pull request. This is considered to be an edge case, but it can happen.

### 6.2.0 - Check #6 : Run latest unit tests
Runs a series of PowerShell scripts using G-CLI that execute the unit tests contained on the unit tests folder.

### 6.2.1 - Check #7 : Build latest PPLs
Runs a series of PowerShell scripts using G-CLI that applies the VIPC, set the LabVIEW token, and build the ppl. This for both 32 and 64 bit versions of LabVIEW 2021.

### 6.2.2 - Check #8 : Build VI Package
Runs a series of PowerShell scripts using G-CLI that builds a VI Package

### 6.2.3 - Check #9 : Second reviewer
Once check #8 is completed, an approver will be assigned by NI. After resolving any review comments from the NI-assigned approver, this check will be considered passed, and NI will merge the code into develop.

**After the code is merged by NI into develop, a VI Package is posted on the artifacts section with the new changes.**

<a name="contributionpracticalexample" />

## Contribution practical examples
in progress
