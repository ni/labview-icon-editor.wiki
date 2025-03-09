1. <a href="#intro">Introduction</a>
1. <a href="#ghactiontestdev">Using the LabVIEW Icon Editor GitHub Actions for Test and Development</a>
1. <a href="#available">GitHub actions available for collaborators</a>
1. <a href="#howtouse">How can i use the GitHub actions on my local system?</a>

<a name="intro"></a>

# Introduction

There is automation available that would save you all the repetitive work necessary to build the icon editor. This is done via GitHub actions that execute PowerShell scipts locally. 

You can use the GitHub actions from your fork by configuring your setup as a runner. This would allow you to benefit from changes to the process being streamlined to yours, as well as giving collaborators the ability to expand it to install VI Packages and testing the VI package installation too.

This page contains everything you need to know in order to use the same CI layer that our build servers would use, and hopefully teach you how to make your own on your own projects since it is generic enough to be reused with some tweaks to it (or improved and collaborated on!)

<a name="ghactiontestdev"></a>

# Using the LabVIEW Icon Editor GitHub Actions for Test and Development

There are **2 main activities** made by collaborators: **TESTING**, and **DEVELOPING** the Icon Editor. Usually, testing and developing a feature is mostly done by the developer, but in order to have the change merged into NI's codebase, a feature needs to be tested by multiple people, while at the same time holding a level of traceability that would make our QA easier.

### Activity #1: **Developing** the Icon Editor

Editing the Icon Editor source requires changes to your setup that would render it useless to test your change without reverting the changes first. As described on the Readme.md, i am briefly mentioning the steps just to get a grasp on how repetitive and tedious these steps can get when they have to be made and reverted 10 times per hour in order to test 10 changes individually.

1. Setting a token on LabVIEW.ini for both 32 and 64-bit LabVIEW 2021
1. Manually moving files to/from vi.lib for 32 and 64-bitLabVIEW 2021
1. Making extra-sure you restart LabVIEW, every time.

This change when made manually can take you ~15 minutes, and requires due diligence especially when having to constantly revert these changes to test the modified version on the LabVIEW IDE.

### Activity #2: **Testing** the Icon Editor

We use VI Packages in order to track changes made to the icon editor, and to collect bugs via GitHub issues in a way that can trace the issue back to a specific VI Package we can reproduce, making our QA easier since we can track that VI Package to a specific place of our timeline of changes.

<img width="345" alt="image" src="https://github.com/user-attachments/assets/9c279b4e-7899-4a00-a3fd-c3ba185130b2" />

A [GitHub action run](https://github.com/ni/labview-icon-editor/actions/runs/13741632917) holds the VI Package used to track the change across multiple developers and testers.

# GitHub actions

GitHub actions can be run by anyone with a GitHub account, given that the prerequisited described from the Readme.md on LabVIEW versions and dependencies are met first.


## List GitHub actions

1. [Build VI Package](https://github.com/ni/labview-icon-editor/actions/workflows/build-vi-package.yml) : Builds 32 and 64 bit Packed Project Libraries for LabVIEW 2021, and creates a VI Package. (~15 minutes to execute)
1. [Disable runner development mode](https://github.com/ni/labview-icon-editor/actions/workflows/disable-runner-development-mode.yml) : Reverts changes made to vi.lib and LabVIEW.ini for LabVIEW 2021 32 and 64-bit. (~2 minutes to execute)

1. [Enable runner development mode](https://github.com/ni/labview-icon-editor/actions/workflows/enable-runner-development-mode.yml) : Make changes to vi.lib and LabVIEW.ini for LabVIEW 2021 32 and 64-bit to allow editing the source. (~2 minutes to execute)
1. [Run unit tests](https://github.com/ni/labview-icon-editor/actions/workflows/run-unit-tests.yml) : Runs the unit tests. This requires for the runner to be set on development mode first or the test will fail. (~5 minutes to execute)

<img width="254" alt="image" src="https://github.com/user-attachments/assets/1b17801b-d136-4507-9e76-7b430d26446c" />

# How to use the Icon Editor GitHub Actions

1. Install powershell
https://github.com/PowerShell/PowerShell/releases/download/v7.5.0/PowerShell-7.5.0-win-x64.msi

1. Download and install git
https://github.com/git-for-windows/git/releases/download/v2.48.1.windows.1/Git-2.48.1-64-bit.exe

1. Restart your system

1. Open your fork, and follow the instructions on how to setup a runner.

1. Add a variable to GlobalBuildEnv

   ```bach
   ICON_BUILD_INFO
   ```

1. Assign it the the following value

    ```bach
    {
      "major": 1,
      "minor": 0,
      "patch": 0,
      "buildCounter": 0
    }
   ```

1. Add a repository variable called:

   ```bach
   AGENTWORKINGFOLDER
   ```

1. Assign it the the following value

    ```bach
    C:\actions-runner\_work\labview-icon-editor\labview-icon-editor
   ```

1. Navigate to the GitHub action that sets your system into development mode and run the workflow manually

    This worklflow is expected to fail on first execution, that is because maybe one LabVIEW execution was open or if one LabVIEW bitness already had been modified.
    
    Run the workflow again, and it will pass.

1. Navigate to the GitHub action that runs unit tests and run the workflow manually

1. Navigate to the GitHub action that builds everything and run the workflow manually.

 *At this stage, you can use GitHub actions to perform any tasks that our build agents can do.*

## Example: Developer experience of making and distributing a change to the icon editor.

Following video shows how a developer changes the colour of the icon editor from gray to green, and how he used his GitHub action on his own self-hosted runner to create a VI Package. 

He then reverts development mode using the GitHub action, installs the VI Package posted on the artifact, and saw how his LabVIEW IDE changes color from gray to green.












