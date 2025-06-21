1. Open a Terminal, and launch following command to install Python3 from Apple:

```shell
xcode-select --install
```

A new window will appear asking about install Developer Tools for macOS. Click on Install.

_NOTE:_ If your macOS is too old and installing Python3 from Xcode is not possible, install it directly from [Python3 Official Download](https://www.python.org/downloads/)

2. Next, update pip (Python package manager) and install ESPTool:
```shell
python3 -m pip install --upgrade pip
python3 -m pip install esptool
```

3. In order to launch `esptool.py`, exec directly with this:
```shell
python3 -m esptool
```

### Optional

Alternatively, but not needed, you can add Python binaries directory to `PATH`:
```shell
~/Library/Python/3.9/bin
```

## Updating ESPTool

To update a current installation of ESPTool to last version:
```shell
python3 -m pip install --upgrade esptool
```

## Updating Python Packages

### See all installed packages
```shell
python3 -m pip list
```

### See all outdated packages
```shell
python3 -m pip list --outdated
```

### Update PIP
```shell
python3 -m pip install --upgrade pip
```

### Update all installed Python packages
```shell
python3 -m pip --disable-pip-version-check list --outdated --format=json | python3 -c "import json, sys; print('\n'.join([x['name'] for x in json.load(sys.stdin)]))" | xargs -n1 python3 -m pip install --upgrade
```