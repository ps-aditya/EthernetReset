# Installation Guide

## Quick Start (Recommended)

### Windows Users

1. **Download the installer:**
   - Download `install.bat` from the [releases page](https://github.com/ps-aditya/EthernetReset/releases)

2. **Run the installer:**
   - Double-click `install.bat`
   - Click **"Yes"** on the UAC prompt

3. **Done!** The system will:
   - Create `C:\EthernetReset` directory
   - Install the main script
   - Create a scheduled task to run automatically

---

## Advanced Installation

### Remote Installation (One-Liner)

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/ps-aditya/EthernetReset/main/src/install.ps1 | iex"
