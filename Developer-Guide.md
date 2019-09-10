# Setup
There is a video [here](https://youtu.be/QFC6N9kOYmc) that shows how to get setup to develop this mod using Github Desktop.

However I would suggest if you are doing anything non-trivial you should consider using [GitKraken](https://www.gitkraken.com/download/windows64) instead. It is almost as easy to install and setup, but provides more powerful functionality than GitHub Desktop.
Once you have installed GitKraken you should make sure to change your default `Pull` mode to  [`Pull (rebase)`](https://support.gitkraken.com/working-with-repositories/pushing-and-pulling/#pull-rebase) so we can keep out `master` branch history linear.

### Steps:
1. Create a github account.
2. If you are a core dev then request access to the main repository via forums or discord, otherwise create your own fork to work in.
3. Install [GitKraken](https://www.gitkraken.com/download/windows64).
4. Clone the main repo (if you are a core dev) or your fork, somewhere OTHER than the `Mods` folder. e.g. `My Documents` or your `Desktop`.
5. Set `Pull` mode to `Pull (rebase)`.
6. Run `DevSetup.bat` in the repository root and follow the instructions (really just read the blurbs if you want to know what it is doing, there isn't anything you need to do except press a key to step through the process). If you run into problems here please ask on the forums or discord for support. You might need to restart after running this.
7. Done!

### What is `DevSetup.bat` doing?
1. It will install git command line tools if they are not already installed, importantly making sure to add them to the PATH. If you already have them installed but NOT in the PATH then this will cause problems. Please either add the git `bin` folder to the PATH, or uninstall them and let `DevSetup.bat` install them how it likes.
2. It will link directories in your git directory to your Mods directory so that the game can find the files it needs to run the mod in the correct location. These links mean that changes you do in the git directory will be reflected in the game without you needing to copy anything. The game sees the same directory you do.
3. It will make the initial build of the DLL. The default build configuration is `Release`. This will take a couple of minutes to build the first time. If you want to use a different configuration then you can run one of the `MakeDLL*.bat` scripts in the `Tools` directory, after you finished running `DevSetup.bat`. `FinalRelease` is the fastest to play with, but takes the longest to build (15 minutes on a fast PC), `Assert` is optimized but has asserts enabled, and as such is good for testing Python and XML changes.

# Development
After you have run `DevSetup.bat` once you do not need to run it (or any other update scripts) again. Compiling of the DLL and backing of the FPKs is automated by tools that are run when the game is started.

## FPKLive
This program keeps .FPK files up to date with content added to the `UnpackedArt` folder. It is run automatically when the game starts up (when our DLL is attached). The first time it runs it will take a while (30s to a minute), as it is making the initial FPK set. On consecutive runs it is a lot faster, as it uses git to determine what files have changed since the initial FPK set was created, and makes a patch containing only those files.
This tool means that new art can be placed into the `UnpackedArt` folder, and nobody needs to worry about manually editing FPK files.

## Autobuild
When the DLL is first loaded by the game it will check if it is up to date (i.e. incorporates the latest code changes). If it is NOT up to date then the DLL is built using the latest changes, and the game restarts automatically and loads the newly updated DLL.
This means that you cannot accidentally run the game with an out of date DLL, and you do not need to worry about building it yourself after pulling from github.
