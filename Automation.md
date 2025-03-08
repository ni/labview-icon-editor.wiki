1. <a href="#intro">Introduction</a>
1. <a href="#githubactions">How GitHub actions improve the icon editor developer experience</a>
1. <a href="#setup">Instructions on how a collaborator can use the icon editor GitHub actions</a>
1. <a href="#githubactions">GitHub actions available for collaborators</a>

<a name="intro" />

# Introduction

There are 2 activities made by collaborators: testing, and developing the icon editor.

# Activity #1: **Developing the icon editor**

Developing the Icon Editor requires unique tokens set on LabVIEW.ini for both 32 and 64-bit LabVIEW 2021, as well as manually moving files from vi.lib for 32 and 64-bit. These are 4 changes you will need to do every time you wish to be able to edit the source code and build a VI Package (plus running the VI Package build spec manually).

These 4 changes will have to be reverted every time you wish to install the VI Package, unless you have an additional setup that hasn't been altered. There is a possibility that human error can affect the results, so you need to be careful on making sure that LabVIEW was restarted in order to reload the token, amongst other possible error cases you will be faced with after having to do it dozens of times.

This process can take you anywhere from 2 to 3 minutes when done manually.

# How GitHub actions improve the Icon Editor's "developer experience"

Powershell scripts used by the GitHub actions are tasked with enforcing the order of operations for enabling the setup to open and edit the source, running unit tests, build a VI package, and reverting the setup back to its original state.

This allows you to switch between developing your change, to testing it. Allowing a developer to squeeze more testing iterations in between its development adventure without the headache of having to troubleshoot because he isn't sure that he followed the order of operations on how to revert development mode.

[See the following example of a GitHub action run that built the icon editor i did on my fork and a VM i had laying around](https://github.com/svelderrainruiz/labview-icon-editor/actions/runs/13740925121).  I followed the instructions on how to setup my runner, and applied them on a VM.

