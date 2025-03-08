1. <a href="#intro">Introduction</a>
1. <a href="#improvedex">How GitHub actions improve the icon editor developer experience</a>
1. <a href="#available">GitHub actions available for collaborators</a>
1. <a href="#howtouse">How can i use the GitHub actions on my local system?</a>

<a name="intro" />

# Introduction

There are 2 activities made by collaborators: **TESTING**, and **EDITING** the icon editor.

## Activity #1: **Editing the Icon Editor Source**

Editing the Icon Editor Source requires some setup steps in order to enable you to edit the source. These steps would disable your setup from being able to test your change on your IDE unless you revert them.

1. Setting a token on LabVIEW.ini for both 32 and 64-bit LabVIEW 2021
2. Manually moving files to/from vi.lib for 32 and 64-bitLabVIEW 2021
3. Making extra-sure you restart LabVIEW, every time.

If you rely on making all the changes manually, creating a VI Package with your changes for others to test regardless of LabVIEW bit-ness can take you anywhere from 30 to 45 minutes based on my personal experience, and requires a strict order of operations.

## Activity #2: **Testing the icon editor**

Testing the icon editor requires a developer to revert the changes made to edit the source.

 A [GitHub action run](https://github.com/ni/labview-icon-editor/actions/runs/13741632917) will contain a VI Package that can install the modified version of the Icon Editor with the latest changes for you to test.

See picture below highlighting in yellow where the VI Package can be found.

![image](https://github.com/user-attachments/assets/e498972c-54ea-49a9-adf4-6420e26a552d)

# How GitHub actions improve the Icon Editor's developer experience

We decided on making our build process for the icon editor public, so that we can benefit from the following advantages of using a standardized workflow across all developers for the icon editor:

1. Using a standardized workflow allows collaborators a structure on how to share changes to integration via submitting a pull request from their fork, which will have already evidence that the integration occurred, by looking at the results of the GitHub action run.
2. If a build fails on our build server, but works on the collaborators fork, the collaborator cannot go into the build server and troubleshoot. This way, the collaborator can validate our build server themselves!
3. Make collaborators spend less time battling the order of operations of a build, and more time doing actual code. 
4. You can run the PowerShell commands locally, using the GitHub action log to get the syntax on how the script executed the script (e.g. if you only want to run unit tests, then you just execute the run_unit_tests.ps1 script on your system just as the GitHub action executed it on the logs, instead of having to wait 10 minutes for a build to finish on our build server).

You can use the GitHub actions from your fork by configuring your setup as a runner. This would allow you to use the Powershell scripts used by the GitHub actions tasked with enforcing the order of operations that enables a setup to perform any of the following operations on demand: 

<img width="254" alt="image" src="https://github.com/user-attachments/assets/1b17801b-d136-4507-9e76-7b430d26446c" />

1. [Make changes to vi.lib and LabVIEW.ini for LabVIEW 2021 32 and 64-bit to allow editing the source](https://github.com/ni/labview-icon-editor/actions/workflows/enable-runner-development-mode.yml) 
2. [Run unit tests (requires to be on development mode)](https://github.com/ni/labview-icon-editor/actions/workflows/run-unit-tests.yml)
3. [Building 32 and 64 bit PPL for LabVIEW 2021 64 bit and creating a VI Package](https://github.com/ni/labview-icon-editor/actions/workflows/build-vi-package.yml)
4. [Revert changes made to vi.lib and LabVIEW.ini for LabVIEW 2021 32 and 64-bit](https://github.com/ni/labview-icon-editor/actions/workflows/disable-runner-development-mode.yml)



# How can i use the GitHub action?



