Because the icon editor is part of the LabVIEW development environment, you need to make changes to installed files in order to set your system into a _**development state**_ we will refer to as a **"dev environment"**.

There is a manual process to set a dev environment, as well as a Powershell based solution used to quickly switch a system between the dev environment and its original state.

Before following this process, create a backup of the following files and folder:
   - \<LabVIEW\>\\resource\\plugins\\lv_icon.lvlibp 
   - \<LabVIEW\>\\vi.lib\\LabVIEW Icon API\\*

After cloning the repo into a development location, and applying the dependencies located on *Tooling\deployment\Dependencies.vipc* to LabVIEW 2021 32 and 64 bits, follow this process to use the automation layer.

1. Open Powershell in *Admin* mode and navigate to *.pipeline\scripts* from your github repo.
2. Modify the following command to point to your github repo and run it: 

   ```bach
   .\DevelopmentMode.ps1 -RelativePath "C:\labview-icon-editor"
   ```

3. Open lv_icon_editor.lvproj in LabVIEW.
4. The top-level VI is in the Project Explorer at __My Computer &#x00BB; resource/plugins &#x00BB; lv_icon.lvlib &#x00BB; lv_icon.vi__.