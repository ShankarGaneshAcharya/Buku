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

**Check 1: Verify pipx version**

```powershell
python -m pipx --version
```

Expected output: A pipx version number, for example:

```text
1.x.x
```

**Check 2: Check pipx package information**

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

**Step 4 complete.**

Continue to Step 5: Add pipx to PATH.
