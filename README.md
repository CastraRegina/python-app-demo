# python-app-demo

App demo how to use python app together with python lib as submodule.

## Project structure

This repository is a Python app that uses a separate Python module as a Git submodule.
The main app and the submodule keep their own source and tests, but the submodule is
nested inside `libs/` so the app can import it.

### Main app, combined with submodule

```text
python-app-demo/
|-- .git/
|-- .gitmodules
|-- README.md
|-- src/
|   |-- app/
|   |   |-- __init__.py
|   |   `-- main.py
|-- tests/
`-- libs/
    `-- python-module-demo/      <-- Git-Submodule
        |-- src/
        |   `-- python_module_demo/
        |       |-- __init__.py
        |       |-- math_utils.py
        |       `-- string_utils.py
        `-- tests/
```

## Setup

### Clone repository

Execute the following from the main project directory:

```bash
git clone https://github.com/CastraRegina/python-app-demo.git
```

### Submodule setup

This project uses `python-module-demo` as a Git submodule inside `libs/`.
To add it, execute the following from the main project directory:

```bash
git submodule add https://github.com/CastraRegina/python-module-demo.git libs/python-module-demo
```

### Set Git user and email

Execute the following from the main project directory:

```bash
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### Create virtual environment

```bash
/usr/bin/python3 -m venv venv
```

### Activate virtual environment

```bash
source venv/bin/activate
```

### Install dependencies

```bash
python3 -m pip install -r requirements.txt
```

### Initialize submodules

```bash
git submodule update --init --recursive
```

### Add submodule to Python path

```bash
export PYTHONPATH="${PYTHONPATH}:$(pwd)/libs/python-module-demo"
```

### Install submodule

```bash
python3 -m pip install -e libs/python-module-demo
```


## Run app

```bash
python3 app.py
```
