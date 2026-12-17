# Installing Buku on Windows 11
*Updated 16 December 2026*

Buku is a command-line bookmark manager written in Python. It lets you store, organize, search, and manage bookmarks from the Windows command line. This guide explains how to install Buku on Windows 11 using `pipx`, which keeps it in its own isolated environment.

---

## Requirements
* **Windows 11**
* **Python 3.11 or later** (required by current `pipx` releases)
* **An internet connection**

---

## Step 1: Check whether Python is installed
1. Press the **Windows key**.
2. Type `PowerShell` and open **Windows PowerShell**.
3. Run:
   ```powershell
   python --version
   ```
   * **If the version is 3.11 or later:** Skip to **Step 4**.
   * **If the version is older than 3.11:** Install a newer version in **Step 2**.
   * **If you see `Python was not found`** or the **Microsoft Store opens:** Continue to **Step 2**. *(Note: If you already use the Python install manager, you can also check `py --version`.)*

---

## Step 2: Install Python
Choose one of these options.

### Option A: Download and install manually
1. Go to [python.org/downloads](https://python.org).
2. Scroll down to **Looking for a specific release?**, find the latest **Python 3.13** release (such as **Python 3.13.18**), and click **Download** to get the Windows installer (64-bit).
3. Run the downloaded installer.
4. On the first screen, check **Add python.exe to PATH**.
5. Click **Install Now**.
6. When the installation finishes, close the installer.

> **Why PATH matters:** `PATH` is the list of folders Windows searches when you run commands. Adding Python to `PATH` lets you run `python` from PowerShell without typing its full file path.

### Option B: Install Python using `winget`
1. List the available versions:
   ```powershell
   winget search Python.Python
   ```
   The first time you run a `winget` command, it may ask:
   ```text
   Do you agree to all the source agreements terms?
   [Y] Yes  [N] No:
   ```
   Type `Y` and press **Enter**. This prompt may appear the first time you use a particular `winget` source. The command then displays a list of available Python versions.

2. Install Python 3.13 (or a later stable release—avoid alpha, beta, or release-candidate builds, as they may be unstable):
   ```powershell
   winget install --id Python.Python.3.13 --exact
   ```

---

## Step 3: Restart PowerShell and verify Python
Close PowerShell, open a new window, and run:

```powershell
python --version
```

If a version number appears, Python is ready.

### If the Microsoft Store opens instead
1. Open **Windows Settings**.
2. Go to **Apps** → **Advanced app settings** → **App execution aliases**.
3. Turn off both **python.exe** and **python3.exe**.
4. Reopen PowerShell and run `python --version` again.

---

## Step 4: Install or upgrade `pipx`
`pipx` installs and manages Python command-line applications in isolated environments.

1. Check whether `pipx` is already installed:
   ```powershell
   python -m pipx --version
   ```
2. **If you see `No module named pipx`**, install it:
   ```powershell
   python -m pip install --user pipx
   ```
   **If it is already installed** and you want the latest version, upgrade it:
   ```powershell
   python -m pip install --user --upgrade pipx
   ```

   > **Note:** You may see a notice that a new release of `pip` is available. This is not an error, and `pipx` does not need to be reinstalled. If you want to update `pip`, run:
   > ```powershell
   > python -m pip install --upgrade pip
   > ```

3. Verify the installation:

   Check the installed pipx version to confirm it runs properly:
   ```powershell
   python -m pipx --version
   ```

   View package details, such as the installation path and dependencies:
   ```powershell
      python -m pip show pipx
   ```
   *(If you have multiple Python versions installed, use the same Python command throughout this guide.)*

---

## Step 5: Add `pipx` to PATH
1. Run:
   ```powershell
   python -m pipx ensurepath
   ```
2. Close PowerShell, open a new window, and run:
   ```powershell
   pipx --version
   ```

If `pipx` is still not recognized, use these full commands in the remaining steps instead:

| Task | Full Command |
| :--- | :--- |
| **Install Buku (Step 6)** | `python -m pipx install buku` |
| **List installed apps (Step 7)** | `python -m pipx list` |
| **Update Buku (Step 10)** | `python -m pipx upgrade buku` |
| **Uninstall Buku (Step 10)** | `python -m pipx uninstall buku` |

---

## Step 6: Install Buku
Install Buku using `pipx`:

```powershell
pipx install buku
```

Wait until the installation finishes. The output should list `buku.exe` and end with `done!`.

---

## Step 7: Verify the installation
Run:

```powershell
buku --version
```

If a version number appears, Buku is ready. You can also run `pipx list` to confirm `buku` is listed.

### If `buku` is not recognized
1. Run `python -m pipx list` and check that `buku` appears. If it does not, repeat **Step 6**.
2. Run `python -m pipx ensurepath`.
3. Close PowerShell and open a new window.
4. Run `buku --version` again.
5. If it still fails, ensure `%USERPROFILE%\.local\bin` is in your user `PATH`: press **Win + R**, type `sysdm.cpl`, and go to **Advanced** → **Environment Variables**.

---

## Step 8: Add a test bookmark
1. Add a test bookmark (`https://example.com`) with the tag `example`:
   ```powershell
   buku -a https://example.com example
   ```
2. List all saved bookmarks to confirm it was added:
   ```powershell
   buku -p
   ```
   If your test entry appears (showing its index number, title, URL, and `# example` tag), Buku is working properly.

---

## Step 9: Find the program and database
The Buku program (`buku.exe`) and your bookmark database (`bookmarks.db`) are stored separately.

* **Find the program:**
  ```powershell
  where.exe buku
  ```
* **Check the database location:**
  The default database path is `%APPDATA%\buku\bookmarks.db` (in PowerShell, `$env:APPDATA\buku\bookmarks.db`). To verify it exists, run:
  ```powershell
  Test-Path "\$env:APPDATA\buku\bookmarks.db"
  ```
  `True` confirms the database is in the default location. `False` means it has not been created yet or is stored in a custom location.

> **Tip:** Back up `bookmarks.db` regularly—it contains all of your saved bookmarks and tags.

---

## Step 10: Update or uninstall Buku
* **To update Buku:**
  ```powershell
  pipx upgrade buku
  ```
* **To uninstall Buku:**
  ```powershell
  pipx uninstall buku
  ```
  Uninstalling removes the Buku program, while leaving your `bookmarks.db` file intact.

---

## Next step: Bukuserver (optional)
**Bukuserver** is the local web interface for Buku. A standard installation may add the `bukuserver` command, but it does not include the extra dependencies required to run the web server. To set it up, follow the companion guide: **Installing Bukuserver on Windows 11**.
