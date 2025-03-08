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

Editing the Icon Editor source requires changes to your setup that would render it useless to test your change without reverting the changes first. As described on the Readme.md, i am briefly mentioning the steps just to get a grasp on how repetitive and tedious they can get when they have to be made and reverted 10 times per hour in order to test 10 changes individually.

1. Setting a token on LabVIEW.ini for both 32 and 64-bit LabVIEW 2021
2. Manually moving files to/from vi.lib for 32 and 64-bitLabVIEW 2021
3. Making extra-sure you restart LabVIEW, every time.

This change when made manually can take you ~15 minutes, and requires due diligence especially when made repeatedly by having to constantly revert these changes to test the modified version on the LabVIEW IDE.

### Activity #2: **Testing** the Icon Editor

We use VI Packages in order to distribute the latest changes, and to collect bugs in a way that can trace back to a specific version, and tracked properly through GitHub issues. 

<img width="345" alt="image" src="https://github.com/user-attachments/assets/9c279b4e-7899-4a00-a3fd-c3ba185130b2" />

A [GitHub action run](https://github.com/ni/labview-icon-editor/actions/runs/13741632917) holds the VI Package for collaborators to install and test the change

# 

1. Using a standardized workflow allows collaborators a structure on how to share changes to integration via submitting a pull request from their fork, which will have already evidence that the integration occurred, by looking at the results of the GitHub action run.
2. If a build fails on our build server, but works on the collaborators fork, the collaborator cannot go into the build server and troubleshoot. This way, the collaborator can validate our build server themselves!
3. Make collaborators spend less time battling the order of operations of a build, and more time doing actual code. 
4. You can run the PowerShell commands locally, using the GitHub action log to get the syntax on how the script executed the script (e.g. if you only want to run unit tests, then you just execute the run_unit_tests.ps1 script on your system just as the GitHub action executed it on the logs, instead of having to wait 10 minutes for a build to finish on our build server).

We decided on making our build process for the icon editor public, so that we can benefit from the following advantages of using a standardized workflow across all developers for the icon editor:

1. Using a standardized workflow allows collaborators a structure on how to share changes to integration via submitting a pull request from their fork, which will have already evidence that the integration occurred, by looking at the results of the GitHub action run.
2. If a build fails on our build server, but works on the collaborators fork, the collaborator cannot go into the build server and troubleshoot. This way, the collaborator can validate our build server themselves!
3. Make collaborators spend less time battling the order of operations of a build, and more time doing actual code. 
4. You can run the PowerShell commands locally, using the GitHub action log to get the syntax on how the script executed the script (e.g. if you only want to run unit tests, then you just execute the run_unit_tests.ps1 script on your system just as the GitHub action executed it on the logs, instead of having to wait 10 minutes for a build to finish on our build server).





