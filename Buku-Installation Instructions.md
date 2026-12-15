# Installing Buku on Windows 11
Buku is a command-line bookmark manager written in Python. It allows you to store, organize, search, and manage bookmarks directly from the Windows command line.
## Step 1: Check whether Python is installed
1.  Press the Windows key.
2.  Type PowerShell.
3.  Open Windows PowerShell.
4.  Execute the following command:
```python
python --version
```
If you see something like Python 3.13.1, Python is installed. Skip to Step 3.

If you see "Python was not found" or the Microsoft Store opens, Python is not installed (or Windows is redirecting the command). Continue to Step 2.

## Step 2: Install Python
You can install Python using either of the following methods.

### Option A: Download and install manually
1.  Visit https://www.python.org/downloads/.
2.  Download the Python 3.13 Windows installer (64-bit).
3.  Run the downloaded installer.
4.  On the first installation screen, tick **Add python.exe to PATH**.
5.  Click **Install Now**.
6.  Wait until the installation finishes.

**Why is Add python.exe to PATH important?**

PATH is a list of folders Windows searches when you execute commands. Adding Python to PATH allows you to run Python directly from PowerShell without specifying its complete installation directory.

### Option B: Install using winget

#### Step 1: Open PowerShell

Click Start, type PowerShell, and open Windows PowerShell or Terminal.

#### Step 2: List the available Python versions
Now Run:

```python
winget search Python.Python
```

The first time you run any winget command, it may ask:

```
Do you agree to all the source agreements terms?
[Y] Yes  [N] No:
```

Type `Y` and press Enter. This prompt appears only once per computer.

The command then shows a list of Python versions.

#### Step 3: Choose a version

Buku requires Python 3.10 or later. The current pipx releases need Python 3.11 or later. Python 3.13 meets both requirements and is a stable choice. You can also choose a later stable release.

Avoid alpha, beta, or release-candidate versions, because they may not be stable.

#### Step 4: Install Python
powershell
winget install --id Python.Python.3.13 --exact

This downloads and installs Python 3.13 using the Windows Package Manager. If you skipped Step 2, the source-agreement prompt from that step appears here instead. Answer Y in the same way.

Tip: to answer the source agreement automatically, add --accept-source-agreements to the command.

#### Step 5: Restart the terminal

Close PowerShell completely and open a new window. The old window does not know about the updated PATH.

#### Step 6: Verify the installation
Now Run:

```python
python --version
```
Example:

`Python 3.15.x`

If it shows a Python version, Python is installed successfully.

**If the Microsoft Store opens instead**

1.  Open Windows Settings.
2.  Navigate to **Apps → Advanced app settings → App execution aliases**.
3.  Turn off the python.exe and python3.exe aliases if they are redirecting commands to the Microsoft Store.
4.  Reopen PowerShell and check Python again.

## Step 3: Install pipx
pipx is a tool that installs and manages Python command-line applications in isolated environments.
Open PowerShell and execute:
python -m pip install --user pipx
Optional checks:
1.  Check the pipx installation. Open PowerShell and execute:
python -m pipx --version
Expected output: you should see a pipx version number, for example 1.x.x. This confirms that pipx is installed and accessible through Python.
2.  Check the pipx package information. Execute:
python -m pip show pipx
Expected output: you should see information similar to:
Name: pipx
Version: 1.x.x
Summary: Install and Run Python Applications in Isolated Environments
Location: C:\Users\<username>\AppData\Roaming\Python\Python313\site-packages
## Step 4: Configure pipx and add it to PATH
After installing pipx, execute:
python -m pipx ensurepath
What does ensurepath do?
pipx uses dedicated directories to store its applications and their executable commands. The ensurepath command adds the required pipx directories to your Windows PATH. This allows you to execute applications such as buku from any PowerShell directory.
Important: After executing the command:
1.  Close PowerShell completely.
2.  Open a new PowerShell window.
3.  Execute:
pipx --version
If a version number appears, pipx is available.
If pipx is not recognized: You may need to add the Python user Scripts directory to PATH or run pipx's ensurepath executable directly from that directory. Restart PowerShell after making PATH changes.
## Step 5: Install Buku
Now you can install Buku. Execute:
pipx install buku
If PowerShell says pipx is not recognized, try:
python -m pipx install buku
Both commands invoke pipx to install Buku. The second command avoids depending on the pipx executable being on PATH. Wait until the installation finishes successfully.
## Step 6: Verify the Buku installation
After installing Buku, execute:
buku --version
Expected result: a Buku version number appears. This confirms that the Buku command is accessible.
You can also verify the installation using:
pipx list
You should see Buku listed among the installed applications.
If Buku is not recognized
If PowerShell displays:
buku is not recognized as the name of a cmdlet, function, script file, or executable program
follow these steps:
1.  Execute pipx list.
2.  Check whether Buku appears in the installed applications.
3.  Execute python -m pipx ensurepath.
4.  Close PowerShell and reopen it.
5.  Try again: buku --version.
6.  If the problem continues, check that the pipx application directory, usually %USERPROFILE%\.local\bin, is included in your Windows PATH.
## Step 7: Test Buku by adding a bookmark
Now that Buku is installed, let's test whether it works.
Add your first bookmark. Execute:
buku -a https://example.com example
Display all bookmarks. Execute:
buku -p
This displays the bookmarks stored in your Buku database. If the example.com bookmark appears, your installation is working correctly.
Additional useful commands:
• Display Buku help: buku --help
• Display the Buku version: buku --version
• List bookmarks: buku -p
## Step 8: Understand where Buku stores its database
Buku automatically creates its bookmark database when it is first used. On Windows, the default database is normally stored in the user's application data directory. You can use Buku's help documentation to check database-related options and configure a custom database location if required.
Installation complete
You have now successfully installed Buku on Windows 11 using pipx. You can start managing bookmarks using PowerShell.
Important distinction: Buku and Bukuserver are separate components. Installing Buku does not automatically install or configure Bukuserver.
