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
4) Use `pip` to create a symlinked, editable Python executable (Python egg). `pip` will use the `setup.py` file to satisfy dependencies and create an entry-point for the program
```bash
$ pip install -e .
```
The above command will automatically create an egg for use in development mode with correct symlinks and satisfied project dependencies. This means that you can now use the "dnikma database integrity" CLI-command shortcut I've made, `dic`, directly from within the virtual environment like so:

5) Enter the interactive shell
```bash
$ dic
```

(Something else neat about a symlinked egg approach such as this; any changes you make in the source code, the symlink will apply that automatically as soon as the file is saved. So any changes in the source code will be reflected directly whenever you run the `dic` command again - no need to "rebuild", or rerun any setup!)

6) Try running the `about` command from within the interactive shell to see some magic (notice the autocomplete)
```bash
$ about
```

7) Try running some of the other available commands shown under the top "Commands" section on the `help`/`?` page.

## Important Elements
### Nubia
[Nubia](https://github.com/facebookincubator/python-nubia) is a library that helps reduce boilerplate, and supplies some neat functionality out of the box, when building interactive/CLI hybrid-based Python programs.
For example, available flags, available commands and help "menus" are achieved under the hood with minimal boilerplate.

Check out the annotations and implementations in the `connect.py` or `pfkd.py` module files for an example.

Only drawback of Nubia is its scarce documentation. However, the [Getting Started](https://github.com/facebookincubator/python-nubia/blob/master/GETTING_STARTED.md) page and [Example](https://github.com/facebookincubator/python-nubia/tree/master/example) do provide some inspiration. 

### MySQL Connector/Python
Official MySQL driver for Python, used for connecting and querying a specified MySQL connection.
- [GitHub](https://github.com/mysql/mysql-connector-python)
- [MySQL Docs](https://dev.mysql.com/doc/connector-python/en/)