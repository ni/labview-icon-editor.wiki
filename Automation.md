1. <a href="#intro">Introduction</a>
1. <a href="#githubactions">How GitHub actions improve the icon editor developer experience</a>
1. <a href="#setup">Instructions on how a collaborator can use the icon editor GitHub actions</a>
1. <a href="#githubactions">GitHub actions available for collaborators</a>

<a name="intro" />

# Introduction

There are 2 activities made by collaborators: testing, and developing the icon editor.

*development mode* requires unique flags set on the LabVIEW INI's for both 32 and 64 bits, as well as manually moving files from vi.lib for 32 and 64 bits. Those are 4 changes you will need to do every time you want to switch between test, and develop environments.

*testing mode* would be a normal setup that would be used to install the VI package. No tokens, or moved files from vi.lib like development mode.

Scope of the GitHub actions on this repo is to assist developers to switch between development and testing mode, as well as to create and publish a VI package onto their own repo for them to distribute.

See the following example of a GitHub action run that built the icon editor. I followed the instructions on how to setup my runner, and applied them on a VM.

### Test and build the icon editor on a runner