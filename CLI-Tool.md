# CLI Tool

This wiki page describes the most important details, along with how to initialize a development environment, for the CLI tool.

## Setup
1) Clone the repo and CD to the root of the folder (`dnikma-thesis-2021/`)
2) Create a Python virtual environment (venv)
```bash
$ python3 -m venv venv
```
**NB: You must repeat the following step (3) every time you open a new terminal instance**

3) Activate the environment for the current terminal instance
```bash
$ source venv/bin/activate
```
4) Use the `setup.py` file to create a Python executable (Python egg) 
```bash
$ python3 setup.py develop
```
The above command will automatically create an egg for use in development mode with correct symlinks and satisfied project dependencies. This means that you can now use the "dnikma database integrity" CLI-command shortcut I've made, `dic` directly from within the virtual environment like so:

5) Achieve a hello world (will show the basic `--help` screen with information on commands and flags)
```bash
$ dic
```

(Something else neat about a symlinked egg approach such as this; any changes you make in the source code, the symlink will apply that automatically as soon as the file is saved. So any changes in the source code will be reflected directly whenever you run the `dic` command again - no need to "rebuild", or rerun any setup!)


6) Try running the `about` command to see some magic
```bash
$ dic about
```

7) Try running some of the other available commands shown under the "Commands" section on the `dic --help` page.

## Important Elements
### Click
Click is a library that helps reduce boilerplate, and supplies some neat functionality out of the box, when building CLI-based Python programs.
For example, available flags, available commands and help "menus" are achieved under the hood with minimal boilerplate.

Check out the annotations and implementations in the `connect.py` or `pfkd.py` module files for an example.

Click documentation can be found here: https://click.palletsprojects.com/en/7.x/