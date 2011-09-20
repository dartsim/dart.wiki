# Linux

## Common Prerequisites
Use the Ubuntu APT tool to install the prerequisites.

1. `sudo apt-get install git-core`. 
2. `sudo apt-get install libwxgtk2.8-dev libwxgtk2.8-dbg cmake cmake-curses-gui`.
## Install and Compiling

### Using ssh on github
1. You need to setup ssh keys before you clone the repo. A tutorial for Linux is given at http://help.github.com/linux-set-up-git/
2. To clone the dart repository use `git clone git://github.com/golems/dart.git`. You should be able to push/pull now.

### Using https on github
1. To clone the dart repository `git clone https://<username>@github.com/golems/dart.git`. Use your github account password while performing push/pull operations.


# Windows

### Downloads
Download the appropriate versions of BOTH of these for your system:

1. Git: [[http://code.google.com/p/msysgit/downloads/list]]
2. Tortoise Git: [[http://code.google.com/p/tortoisegit/downloads/list]]

### Install
1. Install mysgit with all the default settings.
2. Install TortoiseGit with all the default settings.

### Restart

### Cloning a repository

1. Right-click on the desktop or some folder.
2. Choose "Git Clone...".
3. Enter 'https://**username**@github.com/golems/dart.git' in the first field.
4. Press OK, it will ask for your password and then copy the directory.

### Other Functions

Now you have the versioned directory on your computer. You can right click on any of the files in it and do commits, as well as pushes and pulls form the repository.
