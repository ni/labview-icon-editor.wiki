# **LabVIEW Icon Editor CI/CD Workflow**

This document provides an **end-to-end explanation** of the **Build VI Package** GitHub Action you see in `.github/workflows/build-vi-package.yml`. It uses **semantic versioning** (Major/Minor/Patch), a **global build number** derived from existing Git tags, and **automatic** creation of GitHub releases. The action also accommodates **fork** usage by disabling GPG signing if it isn’t running on the official repo (`ni/labview-icon-editor`).

---

## **Table of Contents**

1. [Overview](#overview)  
2. [How It Works](#how-it-works)  
   - [Major/Minor/Patch Bumping](#bumping)  
   - [Global Build Number by Tag Counting](#build-number)  
   - [Release vs. Hotfix](#release-vs-hotfix)  
   - [GPG Signing on Forks](#gpg-signing-on-forks)  
3. [Workflow File Breakdown](#workflow-file-breakdown)  
4. [Usage & Common Scenarios](#usage--common-scenarios)  
   - [For Maintainers](#for-maintainers)  
   - [For Forks](#for-forks)  
5. [Troubleshooting & Tips](#troubleshooting--tips)

---

<a name="overview"></a>
## **1. Overview**

The **Build VI Package** workflow automates:

- **Semantic Versioning** of the LabVIEW Icon Editor builds:
  - **Pull Request Labels** (`major`, `minor`, `patch`) control which version field to increment.
  - If no label is present (or a direct push), it defaults to a **Patch** bump.
- **Global Build Number** is computed by **counting existing tags** that match `v*.*.*-build*`.
- **Tag & Release** creation. After computing the new version (e.g. `v1.2.4-build10`), it creates a **new Git tag** and a **GitHub Release** referencing that tag.
- **Pre-Release** logic on `release/*` branches, which adds an `-rc.<N>` suffix (e.g., `v1.2.4-rc.2-build10`).
- **Fork Handling**: If the repository is a fork, we disable GPG signing for commits and tags (since the fork usually lacks the main repository’s signing keys). This ensures that forked runs don’t fail due to missing GPG configuration.

The workflow runs on:
- **Push** to `main`, `develop`, `release/*`, `hotfix/*`
- **Pull Request** to those same branches
- **Manual `workflow_dispatch`** triggers

---

<a name="how-it-works"></a>
## **2. How It Works**

<a name="bumping"></a>
### **2.1 Major/Minor/Patch Bumping**

1. **Pull Request Label Detection**  
   - If a PR is open, the step **Validate version bump label** ensures you have one of: `major`, `minor`, or `patch`.  
   - Then the step **Determine bump type** sets an output (`bump_type = major/minor/patch`).

2. **No PR or No Label?**  
   - Defaults to **`patch`**. For example, direct pushes to `develop` or `hotfix/*` without a labeled PR result in a patch bump.

3. **Version Calculation**  
   - The script checks the **previous major, minor, patch** from the last tag.  
   - Increments the **selected** field; resets lower fields if needed (e.g., major → zero out minor & patch).

<a name="build-number"></a>
### **2.2 Global Build Number by Tag Counting**

1. We list tags matching the pattern: **`v*.*.*-build*`** (like `v1.2.3-build45`).  
2. **Count** them using a short script, then add **1** to get the new build number.  
3. Example: If we find 45 tags, the next build is `46`.

This ensures **every** build has a **unique** “Build” sub-version. We do not store build numbers in a file; we simply look at existing tags each time.

<a name="release-vs-hotfix"></a>
### **2.3 Release vs. Hotfix**

- **`release/*`** branches produce a **pre-release** suffix: `-rc.<N>` (e.g. `v1.2.4-rc.3-build10`).  
- **`hotfix/*`** or `main` merges produce **final** versions (no `-rc`). If you have an urgent fix, branch off `main` into `hotfix/xxx`, then merge it for a new patch version.

<a name="gpg-signing-on-forks"></a>
### **2.4 GPG Signing on Forks**

- The step `(A) DISABLE GPG SIGNING IF ON A FORK` checks if `github.repository` is **not** `ni/labview-icon-editor`.  
- If it’s a fork, we turn off `commit.gpgsign` and `tag.gpgsign` globally.  
- This prevents failures when the fork tries to sign tags without having the main repo’s GPG keys.  
- After all steps, we re-enable the user’s original config in step `(B)`.

---

<a name="workflow-file-breakdown"></a>
## **3. Workflow File Breakdown**

### **Top-Level Triggers**
```yaml
on:
  push:
    branches:
      - main
      - develop
      - release/*
      - hotfix/*
  pull_request:
    branches:
      - main
      - develop
      - release/*
      - hotfix/*
  workflow_dispatch:
```
- We run on **push** or **pull_request** to the specified branches, plus a manual `workflow_dispatch`.

### **Disable GPG on Forks**
```yaml
if: ${{ github.repository != 'ni/labview-icon-editor' }}
```
- We store the old `commit.gpgsign` and `tag.gpgsign` settings. Then set them to `false`.  
- On a self-hosted runner for your fork, you won’t fail due to missing GPG keys.

### **Check out Code**
```yaml
- name: Check out code
  uses: actions/checkout@v3
  with:
    fetch-depth: 0  # crucial for tag counting
```
- We must do a **full clone** to see all tags for the build number logic.

### **Validate Labels** (PR only)
```yaml
- name: Validate version bump label
  if: ${{ github.event_name == 'pull_request' }}
  ...
```
- Ensures a valid label exists among `major`, `minor`, `patch`. If not found, it fails the job.

### **Determine Bump Type**
```yaml
- name: Determine bump type
  id: bump_type
  uses: actions/github-script@v6
  ...
```
- If it’s a PR, we read the label. Otherwise, default `patch`.

### **Compute Global Build Number (PowerShell)**
```powershell
$allTags = git tag --list 'v*.*.*-build*'
$tagArray = $allTags -split "`r?`n" | Where-Object { $_ -ne "" }
$count = $tagArray.Count
$newBuild = $count + 1
```
- Then we store `newBuild` as an output for subsequent steps.

### **Compute Next SEMVER**
```powershell
# parse existing tag => baseMajor, baseMinor, basePatch
switch ($env:BUMP_TYPE) {
  'major' { $newMajor++ ; $newMinor=0 ; $newPatch=0 }
  'minor' { $newMinor++ ; $newPatch=0 }
  'patch' { $newPatch++ }
}
...
if ($branchName -like 'release/*') {
  $rcSuffix = "rc.$commitsCount"
} ...
```
- Produces something like: `v1.2.4-rc.3-build10` if it’s a release candidate, or `v1.2.4-build10` if final.

### **Create & Push Tag (skip for PR)**
```powershell
$VERSION = "${{ steps.next_version.outputs.VERSION }}"
git config user.name "github-actions[bot]"
git config user.email "github-actions[bot]@users.noreply.github.com"

git tag -a $VERSION -m "Auto-tag by CI for $VERSION"
git push origin $VERSION
```
- For merges or manual pushes, we create the new tag.

### **Build the VI Package**
```powershell
.\pipeline\scripts\Build.ps1 ...
```
- We pass the computed `Major, Minor, Patch, Build` to your build script.

### **Upload Artifact** (the `.vip` file)
```yaml
- uses: actions/upload-artifact@v4
  with:
    name: ${{ steps.next_version.outputs.VERSION }}
    path: "builds/VI Package/*.vip"
```
- This preserves the build output in the Actions tab.

### **Create GitHub Release** (skip for PR)
```yaml
- name: Create GitHub Release
  if: ${{ success() && github.event_name != 'pull_request' }}
  uses: actions/github-script@v6
  ...
```
- If the release is `-rc`, we mark it as `prerelease: true`.
- Otherwise, it’s a final release.

### **Re-enable GPG** (Fork Only)
- If we changed `commit.gpgsign` or `tag.gpgsign` on the fork, revert them.

---

<a name="usage--common-scenarios"></a>
## **4. Usage & Common Scenarios**

<a name="for-maintainers"></a>
### **4.1 For Maintainers**

1. **Merging a Feature Branch**  
   - If you open a PR labeled `minor`, once merged into `develop` or `main`, you get a new tag: e.g. `v1.3.0-build47`.
2. **Release Branch**  
   - Branch off `develop` => `release/x.y.z`. Each commit there triggers an **RC** version: e.g. `-rc.1-build48`, `-rc.2-build49`, etc.  
   - Merge that branch into `main` to finalize the version.
3. **Hotfix**  
   - Branch off `main` => `hotfix/bugfix-...`. After merging, you get a final patch version, e.g. `v1.2.4-build50`.
4. **Check Logs**  
   - If the script fails at “Create & push tag,” confirm you have `contents: write` permissions and tag pushing isn’t restricted.

<a name="for-forks"></a>
### **4.2 For Forks**

1. **Fork the Repo**  
   - The same workflow file runs.  
2. **GPG**  
   - The workflow disables GPG signing automatically because you don’t have the main repo’s GPG key.  
3. **Your Own Tags & Releases**  
   - The fork’s tag space is separate, so your build number is local to you.  
   - If you open a PR from your fork to upstream, the **upstream** action runs after merging, creating tags in the main repo.  
4. **Labeling**  
   - You can label your fork’s PR to `develop` or `main` in your fork. If you want to merge it upstream, open a PR to the main repo with the label as well.

---

<a name="troubleshooting--tips"></a>
## **5. Troubleshooting & Tips**

1. **Bash vs. PowerShell**  
   - We use **PowerShell**. If you see an error like `The term 'VERSION=...' is not recognized`, you might have leftover Bash syntax. Make sure to do `$VERSION = "..."`.
2. **Tag Not Found**  
   - If you have zero tags yet, the action sets `MAJOR=0, MINOR=0, PATCH=0`, which is fine for initial runs.  
3. **Tag Count Off**  
   - Deleting or rewriting tags can cause the build number to skip or revert. Generally, avoid removing old tags.
4. **Workflow Doesn’t Create Release**  
   - The final steps skip if it’s a Pull Request. For a “real” release, you must push or merge to `main` (or `hotfix/*`).  
5. **Manual `workflow_dispatch`**  
   - If you run the workflow manually, it defaults to `patch` bump.  
   - You can edit the script if you want an input parameter for major/minor/patch.

With these details, you can fully utilize the Build VI Package workflow, ensuring clear **semantic versioning**, a **monotonically increasing build number**, and smooth merges whether you’re a **maintainer** or using a **fork** of the repository.