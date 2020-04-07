### Comptability
Version `1.4-1.9+` is only compatible with Python 3.6 or 3.7

Version `1.0-1.3` is compatible with Python 2 & 3

### Pre-Requisites
Please be sure to run the appropriate Python 3 [installer](https://www.python.org/downloads/) before preceding with the installation.

On the following screen of the installer, be sure the checkbox next to `Add Python to environment variables` is **checked** like so...
![screenshot](https://d.pr/i/JNFcQT+)

### Installation

1. Download the zip or clone the repo with Git on your local machine.

2. Install the dependencies using the following command inside Command Prompt (Windows) or Terminal (Mac). If you use `Python.exe`, it will **not** work.

    ```
    python -m pip install -r requirements.txt
    ```

4. Edit the `config.ini` inside your favorite text editor. I have put lots of comments to explain what each option does.

5. Now you need to make your terminal know where to find the checker files, so type the following command in Command Prompt or Terminal.

```
cd path
```

_Note:_ Do not type the actual word `path`. Instead, type the direct path to the username checker folder you downloaded and extracted.

6. Run the script via command line using the following command

    ```
    python og.py
    ```
If it says the file cannot be found, you are using an outdated version of this program. Either change the command as follows or download the latest version.

```
python OGCheckr.py
```

If you still need help, please join the [Domaincord Discord community](https://domaincord.com/discord) for free support :)