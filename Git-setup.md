# Linux
## Common Prerequisites
Use the Ubuntu APT tool to install the prerequisites.

1. `sudo apt-get install git-core`. 
2. `sudo apt-get install libwxgtk2.8-dev libwxgtk2.8-dbg cmake cmake-curses-gui`.

## Install and Compiling

### Using ssh on github
1. You need to setup ssh keys before you clone the repo. A tutorial for Linux is given at http://help.github.com/linux-set-up-git/
2. To clone the dart repository use `git clone git://github.com/golems/rst.git`. You should be able to push/pull now.

### Using https on github
1. To clone the dart repository `git clone https://<username>@github.com/golems/rst.git`. Use your github account password while performing push/pull operations.