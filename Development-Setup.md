1. Clone the git repo, e.g. from git bash, run `git clone https://github.com/pizzaoverhead/FreeIva.git`
1. In Visual Studio (or your choice of IDE), set the reference path to your KSP install directory:
   1. In the Solution Explorer, right-click on the FreeIva project and select Properties.
   1. In the Properties window, select the Reference Paths tab.
   1. Browse to the install folder, i.e. the folder that contains KSP_x64.exe.
   1. Click Add Folder, making sure that the path has the trailing '\\' character, e.g. `C:\Games\Kerbal Space Program\`
1. You should now be able to build FreeIva and copy the FreeIva.dll on top of an existing FreeIva install to update it.
1. Instead of copying the dll each time, set up a junction to automatically mirror your development folder to the GameData folder.
   1. Delete your current install of FreeIva from the KSP\GameData folder.
   1. From a command prompt, run the following, with the paths changed to match your environment:
   * `mklink /J "C:\Games\Kerbal Space Program\FreeIva" "C:\dev\KSP\FreeIva"`
1. Follow the guide here to set up debugging: [https://gist.github.com/gotmachine/d973adcb9ae413386291170fa346d043](https://gist.github.com/gotmachine/d973adcb9ae413386291170fa346d043)