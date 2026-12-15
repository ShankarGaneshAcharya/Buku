# Installing Buku on Windows 11

Buku is a command-line bookmark manager written in Python. It lets you store, organize,
search, and manage bookmarks from the Windows command line. This guide installs Buku
with pipx, which keeps it in its own isolated environment.

## Requirements

- Windows 11
- Python 3.11 or later (required by current pipx releases; Buku itself needs Python 3.10
or later)
- An internet connection

## Step 1: Check whether Python is installed

1. Press the **Windows** key.
2. Type PowerShell .
3. Open **Windows PowerShell**.
4. Run the following command:

```powershell
python --version
```
- If the output shows Python 3.11 or later (for example, Python 3.13.x ), Python is
installed. Skip to Step 4.
- If the version is older than 3.11, install a newer version in Step 2.
- If you see "Python was not found" or the Microsoft Store opens, Python is not
installed, or Windows is redirecting the command. Continue to Step 2.

## Step 2: Install Python

Choose one of the following options.

### Option A: Download and install manually

1. Go to https://www.python.org/downloads/.
2. Download the Python 3.13 Windows installer (64-bit).
3. Run the downloaded installer.
4. On the first screen, select the **Add python.exe to PATH** checkbox.
5. Click **Install Now**.
6. Wait until the installation finishes, then close the installer.

**Why is "Add python.exe to PATH" important?**

PATH is a list of folders that Windows searches when you run commands. Adding Python
to PATH lets you run Python from PowerShell without typing its full installation path.

### Option B: Install with winget

#### 2.B.1. Open PowerShell

Open PowerShell if it is not already open.

#### 2.B.2. List the available Python versions

```powershell
winget search Python.Python
```

The first time you run any winget command, it may ask:

```powershell
Do you agree to all the source agreements terms?
[Y] Yes  [N] No:
```
Type `Y` and press **Enter**. This prompt appears only once per computer. The command
then shows a list of Python versions.

#### 2.B.3. Choose a version

Buku requires Python 3.10 or later. Current pipx releases need Python 3.11 or later. Python
3.13 meets both requirements and is a stable choice. You can also choose a later stable
release. Avoid alpha, beta, and release-candidate versions, because they may not be
stable.

#### 2.B.4. Install Python

```powershell
winget install --id Python.Python.3.13 --exact
```

This downloads and installs Python 3.13 using the Windows Package Manager. If you
skipped the search in item 2, the source-agreement prompt appears here instead. Answer
`Y` in the same way.

> **Tip:** To accept the source agreement automatically, add `--accept-source-
agreements` to the command.

## Step 3: Restart PowerShell and verify Python

This step applies to both options in Step 2.

Close PowerShell completely and open a new window. The old window does not know
about the updated PATH. Then run:

```powershell
python --version
```

Example output: `Python 3.13.x` . If a version number appears, Python is installed
successfully.

**If the Microsoft Store opens instead**

1. Open Windows **Settings**.
2. Go to **Apps → Advanced app settings → App execution aliases**.
3. Turn off the `python.exe` and `python3.exe` aliases if they redirect commands to the
Microsoft Store.
4. Reopen PowerShell and check Python again.

## Step 4: Install or Upgrade pipx

pipx is a tool that installs and manages Python command-line applications in isolated environments.

### 1. Check whether pipx is already installed

Open PowerShell and run:

```powershell
python -m pipx --version
```

- If a version number appears, pipx is already installed for the Python interpreter currently being used.
- If you see `No module named pipx`, pipx is not installed for the Python interpreter currently being used. Continue to Step 3.

**Important:** If you have multiple Python versions installed, pipx might be installed for a different Python interpreter. Make sure you use the same Python interpreter consistently throughout this guide.

### 2. If pipx is already installed, upgrade it if necessary

If pipx is installed but you want to upgrade it to the latest available version, run:

```powershell
python -m pip install --user --upgrade pipx
```

This command upgrades the existing pipx installation for the current Python interpreter.

If your installed version is already current, you do not need to upgrade it.

### 3. If pipx is not installed, install it

If the previous check returned `No module named pipx`, run:

```powershell
python -m pip install --user pipx
```

This installs pipx for the current Windows user and Python interpreter.

### 4. Verify the pipx installation

After installing or upgrading pipx, run the following commands.

**Check 4.4.1: Verify pipx version**

```powershell
python -m pipx --version
```

Expected output: A pipx version number, for example:

```text
1.x.x
```

**Check 4.4.2: Check pipx package information**

```powershell
python -m pip show pipx
```

Expected output is similar to:

```text
Name: pipx
Version: 1.x.x
Summary: Install and Run Python Applications in Isolated Environments
Location: C:\Users\<username>\AppData\Roaming\Python\Python313\site-packages
```

If both commands display the expected information, pipx is successfully installed and working.

## Step 5: Add pipx to PATH

After installing pipx, run:

```powershell
python -m pipx ensurepath
```

**What does ensurepath do?**

Pipx stores its applications and their commands in dedicated folders. The `ensurepath`
command adds those folders to your Windows PATH, so you can run applications such as
`buku` from any PowerShell directory.

> **Important:** PATH changes apply only to new PowerShell windows.

After the command finishes, close PowerShell completely and open a new window. Then
run:

```powershell
pipx --version
```
If a version number appears, pipx is available.

**If pipx is not recognized**

Use `python -m pipx` in place of `pipx` for every pipx command in this guide. This does
not depend on PATH. To make the `pipx` command work directly, add the Python user
Scripts folder to your PATH, usually `%APPDATA%\Python\Python313\Scripts`, and then
open a new PowerShell window.

## Step 6: Install Buku

Now Run:

```powershell
pipx install buku
```

If PowerShell says that pipx is not recognized, run:

```powershell
python -m pipx install buku
```

Both commands use pipx to install Buku. The second command does not depend on the
pipx executable being on PATH. Wait until the installation finishes.

A successful installation ends with lines like these (the wording can vary slightly between
pipx versions):

```powershell
 installed package buku 5.x, installed using Python 3.13.x
  These apps are now globally available
    - buku.exe
done!
```

If you see `done!` and `buku.exe`, the installation worked.

## Step 7: Verify the Buku installation

There are several ways to confirm that Buku is installed. You can use any one of them.

Method 1: Check the Buku version

```powershell
buku --version
```

If a version number appears, Buku is installed and the `buku` command runs from the
terminal.

Method 2: List the pipx packages

```powershell
pipx list
```

You should see an entry for `buku` with its version number and the app `buku.exe`. This
confirms that pipx installed Buku.

Method 3: List the pipx packages using Python

```powershell
python -m pipx list
```

Use this command if `pipx` is not recognized. The output should show the same `buku`
entry and `buku.exe`.

> **Note:** Methods 2 and 3 confirm only that Buku is installed. To confirm that the `buku`
command runs from the terminal, use Method 1.

Troubleshooting

**If Buku is not recognized**

If PowerShell displays this message:

`buku : The term 'buku' is not recognized as the name of a cmdlet, function, 
script file, or executable program.`

follow these steps:

1. Run `python -m pipx list`.
2. Check whether `buku` appears in the list of installed packages. If it does not, repeat
Step 6.
3. Run `python -m pipx ensurepath`.
4. Close PowerShell completely and open a new window.
5. Run `buku --version` again.
6. If the problem continues, check that the pipx apps folder, usually
`%USERPROFILE%\.local\bin`, is in your Windows PATH. To check, open **Environment
Variables** (press **Win** + **R**, type `sysdm.cpl`, then go to **Advanced → Environment
Variables**) and look for this folder under **Path** in the user variables.

If you installed Buku with pip instead of pipx, add the Python Scripts folder shown in the
installation warning to your PATH instead.

## Step 8: Test Buku by adding a bookmark

To test that Buku works, add your first bookmark:

```powershell
buku -a https://example.com example
```

Then display all bookmarks:

```powershell
buku -p
```
If the example.com bookmark appears, your installation is working correctly.

## Step 9: Find the Buku database

Buku creates its bookmark database the first time you use it. On Windows, the default
location is:

```powershell
%APPDATA%\buku\bookmarks.db
```

Paste this path into the File Explorer address bar to open the folder. Back up this file
occasionally, because it holds all of your bookmarks. Run `buku --help` to see the
database-related options, including how to use a custom database location.

Updating and uninstalling

```powershell
pipx upgrade buku
pipx uninstall buku
```

Bukuserver (optional)

Buku and Bukuserver are separate components. Installing Buku does not install or
configure Bukuserver. To install Buku together with Bukuserver, run:

```powershell
pipx install "buku[server]"
```

If Buku is already installed, add `--force` to the command.

Installation complete

You have installed Buku on Windows 11 using pipx. You can now manage your bookmarks
from PowerShell.



