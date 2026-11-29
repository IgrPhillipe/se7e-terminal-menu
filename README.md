# Se7e Terminal Menu

Terminal menu for browsing sample users, classes and groups stored as JSON files, navigated with the arrow keys. It is an early command-line prototype with menu labels in Portuguese.

## Features
- Arrow-key menu built with `curses`: Up and Down move the selection, Enter runs it
- Greeting option that prints "Hello, World!"
- Data submenu that prints the users, classes or groups from `database/`
- Exit option that stops the menu loop

## Tech Stack
- **CLI:** Python 3, curses (standard library only)
- **Data:** JSON files

## Getting Started

### Prerequisites
- Python 3 on macOS or Linux (`curses` is not bundled with Python on Windows)

### Installation
```bash
git clone git@github.com:IgrPhillipe/se7e-terminal-menu.git
cd se7e-terminal-menu
```
No third-party packages are needed: `requirements.txt` only lists standard library modules.

### Running
```bash
python3 main.py
```
Run it from the repository root, since the JSON files are read with relative paths.

## Project Structure
```text
main.py       entry point and main menu options
utils/        arrow-key menu built on curses
functions/    menu actions: greeting, data listing, exit
database/     sample users, classes and groups as JSON
```

## Context
Early prototype from May 2023; the sample data models school classes, tutors and student groups. No longer maintained.

## License
MIT. See [LICENSE](LICENSE).
