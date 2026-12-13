> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

<p align="center">
  <img src="assets/icon.png" alt="Cleanix" width="128">
</p>

<h1 align="center">Cleanix</h1>

<p align="center">A Windows app that shows what is using up your disk space and helps you clean it up without deleting anything important.</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NV81Z29GK9R">
    <img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="متوفر على متجر مايكروسوفت" height="48">
  </a>
</p>

![Cleanix interface](v2/msix/store/screenshots/02-folders.png)

## Why I built it

Whenever the C: drive filled up, I would open folders one by one looking for the cause, then hesitate at every file: is it safe to delete, or will it break some program? So I wrote a tool that lists folders from largest to smallest and tells you what each file is, which program it belongs to, and whether it can be deleted.

## What it does

- Scans any drive or folder and ranks folders by size and percentage of usage
- Shows the largest files, with filtering by type: videos, documents, programs, and compressed files
- When you select a file, it shows its type, associated program and publisher, with a color-coded rating: safe to delete, needs review, do not delete
- Detects duplicate files by comparing their content, not their names
- The “Speed up computer” button clears `%TEMP%` files and empties the Recycle Bin with a single confirmation
- The Junk tab cleans browser caches and crash dumps while keeping the folders themselves
- Regular deletion moves files to the Recycle Bin, and system folders and your core folders are protected from deletion
- The interface is fully Arabic and right-to-left

## Download

**Recommended method — Microsoft Store:**

Download the app directly from the [Microsoft Store](https://apps.microsoft.com/detail/9NV81Z29GK9R); it installs and updates automatically.

**Alternative — from GitHub:**

From the [Releases](https://github.com/dvlinuxx-max/Cleanix/releases/latest) page:

- `Cleanix-Setup-2.2.0.exe` — installer
- `Cleanix-2.2.0-portable.exe` — portable version that runs directly without installation

## Running from source

Requires Windows and Python 3.9 or later with tkinter.

```
pip install -r requirements.txt
python Cleanix.py
```

Or run the `Run.bat` file.

## Building

```
cd v2
pyinstaller --noconfirm --clean Cleanix.spec
ISCC.exe installer.iss
```

The executable is generated in `v2/dist` and the installer in `v2/Output`. The Microsoft Store package is built via `v2/msix/build_msix.py`.
The program is open source and part of Al-Hadara University College projects — Student Projects.
## License

This project is open source under the MIT License; see the [LICENSE](LICENSE) file.

Mohamed Abdelrahman — [mohmadev.com](https://mohmadev.com/)

---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
