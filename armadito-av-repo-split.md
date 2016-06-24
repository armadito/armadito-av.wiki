## Current organisation

The code is inside a unique repository, containing core/, gui/ and modules/

Developing a new module is not easy (see the PDF module which is splited between 2 repositories)

## Proposal

Split the armadito-av repository into:

* armadito-module-h1 for the H1 module (yet modules/moduleH1)
* armadito-module-clamav for the clamav module (yet modules/clamav)
* armadito-gui for the gui (yet gui/)
* armadito-windows-driver for the driver (yet windows-driver/)

Pros:

* more clear and modular
* one single licence per repo
* ease development of third-party modules
* ease phasing out deprecated modules

Cons:

* building the stuff requires cloning several repositories
* on windows, building the installer may be more complicated (to be checked)

## HOWTO

Split the history using git subtree http://stackoverflow.com/questions/359424/detachmove-subdirectory-into-separate-git-repository/17864475#17864475 or https://help.github.com/articles/splitting-a-subfolder-out-into-a-new-repository/ (must check which method is the right one)

In fact right command is:

    git clone github.com:armadito/armadito-av armadito-mod-h1
    cd armadito-mod-h1
    git filter-branch --subdirectory-filter modules/moduleH1 -- --all
    git remote remove origin
    git remote add github.com:armadito/armadito-mod-h1
    git push -u origin DEV

### windows

* copy Visual Studio project to the repo they belong to (i.e. moduleH1 to armadito-module-h1/build/windows)
* create a separate solution for each module
* this solution locates the .h and the .lib in the armadito-av directory which must be at a fixed path relative to the module solution
* finish ArmaditoInstall project that copies the .h and the .lib at a specific directory
* recompile moduleH1 in this new architecture
* make separate scripts for windows dependencies .zip generation (one for core/, one for clamav/)

### linux

Nothing to do for linux, it works already like this.

### github

Once moduleH1 and moduleClamav are moved, push to github the splited repos:

* armadito-gui
* armadito-module-h1
* armadito-module-clamav
* armadito-windows-driver

The current repo (armadito-av) will keep its history a priori (to be checked)



