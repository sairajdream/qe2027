# QE2027

A ready-made Linux desktop for DFT. Runs in your web browser on Mac, Windows and Linux.

## What's installed
- Quantum ESPRESSO 7.6 (full)
- PWTK 3.2
- Viewers: XCrySDen, Avogadro, VESTA ([see note](#vesta))
- Plots: gnuplot and Grace (xmgrace)
- Python and conda: numpy, scipy, matplotlib, ASE, pymatgen
- QE Input Builder ([qeinput](https://github.com/sairajdream/qeinput))
- AI Helper ([free-ai-terminal](https://github.com/sairajdream/free-ai-terminal))
- Git, GitHub Sync, tmate

## You need
- 8 GB RAM or more
- 10 GB free disk space
- Permission to install apps on your laptop

## Videos
- **Mac:** [mhvn.uk/qe2027_mac](https://mhvn.uk/qe2027_mac)
- **Windows:** [mhvn.uk/qe2027_windows](https://mhvn.uk/qe2027_windows)
- **Linux:** [mhvn.uk/qe2027_linux](https://mhvn.uk/qe2027_linux)

---

## Step 1: Start the downloads first

The image is big. Start it now; it downloads while you do Step 2.

**1. QE2027 image** (pick one):
- **Mac with Apple chip (M1 or newer), or Windows on ARM:** [QE2027_image_ARM.tar](https://github.com/sairajdream/qe2027/releases/download/v2.0/QE2027_image_ARM.tar) (1.7 GB)
- **All other computers** (Windows, Linux, Intel Mac): [QE2027_image_Intel_AMD.tar](https://github.com/sairajdream/qe2027/releases/download/v2.0/QE2027_image_Intel_AMD.tar) (1.6 GB)
- Which Mac? Apple menu > **About This Mac**. *Chip: Apple M…* = Apple chip.

**2. QE2027 launcher** (small):
- **Mac:** [QE2027_Mac.zip](https://github.com/sairajdream/qe2027/releases/latest/download/QE2027_Mac.zip): double-click to unzip.
- **Windows:** [QE2027_Windows.zip](https://github.com/sairajdream/qe2027/releases/latest/download/QE2027_Windows.zip): right-click > **Extract All** > **Extract**.
- **Linux:** [QE2027_Linux.zip](https://github.com/sairajdream/qe2027/releases/latest/download/QE2027_Linux.zip): right-click > **Extract Here**.

**3. Keep the image file in Downloads.** The first Start finds it there.

<details>
<summary>No image file, or it's on a USB stick?</summary>

- **No file:** fine. The first Start downloads QE2027 itself (10 to 20 minutes).
- **USB stick:** copy the file into **Downloads**.
- **Other folder:** in Terminal / Command Prompt, type `docker load -i ` (with a space), drag the file in, press Enter.

</details>

## Step 2: Install Docker (one time)

Docker is a free app that runs ready-made Linux systems like QE2027.

<details>
<summary><b>Mac</b></summary>

1. Download **Docker Desktop**: https://www.docker.com/products/docker-desktop/
   - Choose **Apple Silicon** or **Intel chip** to match your Mac.
2. Open the file. Drag **Docker** into **Applications**.
3. Open **Docker** > **Accept** > skip sign-in.
4. Wait until the whale 🐳 in the menu bar stops moving.

</details>

<details>
<summary><b>Windows</b></summary>

1. Check virtualisation is on:
   - **Task Manager** (Ctrl+Shift+Esc) > **Performance** > **CPU**.
   - It must say **Virtualization: Enabled**. If not, see [Problems](#problems).
2. Install WSL (Docker needs it):
   - Start > type `cmd` > right-click **Command Prompt** > **Run as administrator**.
   - Run:
     ```
     wsl --install --web-download
     ```
   - Restart the laptop.
3. Download **Docker Desktop**: https://www.docker.com/products/docker-desktop/
4. Run the installer. Keep **Use WSL 2** ticked.
5. Restart if asked.
6. Open **Docker Desktop** > **Accept** > skip sign-in.
7. Wait for **Engine running** (bottom left).

WSL problems? See [Problems](#problems).

</details>

<details>
<summary><b>Linux</b></summary>

1. In a terminal:
   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER
   ```
2. Log out and log back in.

</details>

## Step 3: Start

Open Docker first.

<details>
<summary><b>Mac</b></summary>

1. Double-click **QE2027.command**.
2. First time only, macOS blocks it:
   - Click **Done**.
   - **System Settings** > **Privacy & Security** > scroll down > **Open Anyway**.
   - Double-click **QE2027.command** again.
3. Press **Enter**.

</details>

<details>
<summary><b>Windows</b></summary>

1. Double-click **QE2027.bat**.
2. First time only, *"Windows protected your PC"*: **More info** > **Run anyway**.
3. Press **Enter**.

</details>

<details>
<summary><b>Linux</b></summary>

1. In the folder with the file: `bash qe2027.sh`
2. Press **Enter**.

</details>

- First start: about 1 minute with the image file, 10 to 20 minutes without.
- After that: a few seconds.
- Your browser opens the desktop at **http://localhost:6080**.

## Step 4: Stop

- Open **QE2027** > type **2** > Enter.
- Everything is kept for next time.
- Closing the browser does **not** stop QE2027. Go back with http://localhost:6080.

---

## The menu

| | What it does |
|---|---|
| **1 Start** | Starts QE2027, or continues where you left off |
| **2 Stop** | Pauses QE2027. Nothing is lost |
| **3 Update** | Gets the latest version (when the instructor asks) |
| **4 Reset** | Fresh system, if something is broken |

- Update and Reset keep your **dft_work** files, GitHub login and keys.
- Apps you installed yourself must be installed again.

## Your files

- Save your work in **My Work Folder** (desktop icon). In the Terminal: `cd ~/work`
- It's the **dft_work** folder on your own computer (made at the first Start):
  - Windows: `C:\Users\<your name>\dft_work`. Quick way: File Explorer > address bar > type `%USERPROFILE%\dft_work` > Enter.
  - Mac: `/Users/<your name>/dft_work`. Quick way: Finder > Cmd+Shift+G > type `~/dft_work` > Enter.
  - Linux: `/home/<your name>/dft_work`
- Only this folder is shared. QE2027 can't see the rest of your computer.
- Never deleted, even by Update or Reset.

## Quick tips

- Run QE: `mpirun -np 2 pw.x -in scf.in > scf.out`
- QE examples and pseudopotentials: `~/espresso`
- PWTK examples: `~/pwtk`
- Install more apps: `sudo apt update`, then `sudo apt install <name>` (or `pip install <name>`)
- **GitHub Sync** (desktop icon) backs up your work to GitHub.
- Copy and paste:
  - **Mac:** Cmd+C, Cmd+V
  - **Windows, Linux:** Ctrl+V to paste. In the Terminal, copy with Ctrl+Shift+C.
  - Chrome/Edge ask to **see your clipboard** once: click **Allow**.
  - Safari/Firefox: paste with the keyboard only.

## Open files and plots

- Open any file with the right app: `gio open <file>`
  - Images (PNG, JPG): image viewer
  - PDF, EPS: Atril (install it first, below)
  - Text and scripts: text editor
- Or double-click the file in **My Work Folder**.
- `open` and `xdg-open` don't work here. Use `gio open`.
- Install Atril (for PDF and EPS files), once:
  ```
  sudo apt update
  sudo apt install -y atril ghostscript
  ```
- Install again after **Update** or **Reset**.
- Tip: in gnuplot, save plots as PNG: `set terminal pngcairo` and `set output "plot.png"`

## VESTA

Free for academic use, but its licence doesn't let us include it, so:
- **Windows, Linux, Intel Mac:** double-click the **VESTA** icon > type `yes` > it downloads (25 MB, once).
- **Mac with Apple chip:** doesn't run inside QE2027.
  - Install the Mac version: https://jp-minerals.org/vesta/en/download.html
  - Open your files from **dft_work**.

## Problems

| Problem | Fix |
|---|---|
| Windows: "Virtualization: Disabled" or Docker says "Virtualization support not detected" | Restart > open BIOS (F2, F10, Del or Esc while starting) > enable **Intel Virtualization Technology (VT-x)** or **SVM Mode** (AMD) > save and exit. |
| WSL: "Not enough memory resources" | Restart the laptop, then run `wsl --install --web-download` again (as administrator). |
| Docker asks to update WSL | As administrator: `wsl --update --web-download` |
| "Docker is not installed" | Do Step 2. |
| "Docker didn't start" | Open Docker, wait until it's ready, Start again. |
| "Download failed" | Start again (it continues), or download the [image file](#step-1-start-the-downloads-first). |
| "That file is incomplete or damaged" | Delete the image file and download it again. |
| Browser: "can't connect" | Wait 10 seconds, reload. |
| Grey screen or "Disconnected" | Reload the page. |
| Calculation slow or killed | Use `mpirun -np 1`, close other apps. |
| Something is broken | Menu **4 Reset**. |

Still stuck? Send the instructor a screenshot.

## Remove QE2027

Stop QE2027, then in Terminal / Command Prompt:
```bash
docker rm -f qe2027
docker rmi ghcr.io/sairajdream/qe2027:latest
docker rmi ghcr.io/sairajdream/qe2027:2.0
docker volume rm qe2027-persist
```
- Your dft_work folder is kept.
- "No such image" is fine.

---
Instructor: Dr Sai Raj Ali
