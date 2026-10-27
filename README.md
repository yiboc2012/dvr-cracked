# DVR Doctor (Rebuilt Pro Runtime)

Portable local runtime environment and runner for **DVR Doctor v0.4.33**.

---

## 🚀 Quick Start (How to Run)

### Method 1: Double-Click (macOS Finder)
Simply double-click the launcher script in Finder:
* **`Launch_DVR_Doctor.command`**

*(Terminal will open automatically, launch the application window, and keep it running smoothly.)*

---

### Method 2: Terminal (One Command)
```bash
cd /Users/yibochen/Documents/appdvrv2/rebuilt_app
./run.sh
```

---

## 🔑 Testing Key (Hardkey)

DVR Doctor is currently configured with a local developer test key so you can evaluate all **DVR Doctor Pro** features (including DeepClean neural processing and 4K/60fps upscaling) without activation modal dialogs.

### To Remove or Disable the Key:

* **Temporarily via CLI** (without modifying files):
  ```bash
  ./run.sh --no-hardkey
  ```

* **Permanently in Code**:
  Open `rebuilt_app/run_app.py` and set line 32 to `False`:
  ```python
  ENABLE_HARDKEY = False
  ```

---

## 🛠 Command Line Options

| Command | Description |
| :--- | :--- |
| `./run.sh` | Launch the main GUI application |
| `./run.sh /path/to/flight.mp4` | Launch the app and open a video file directly |
| `./run.sh --check` | Run a full environment & dependency diagnostic check |
| `./run.sh -v` / `--version` | Display application version |
| `./run.sh --clean <file>` | Run the headless video restoration pipeline |
| `./run.sh --no-hardkey` | Run in standard unactivated mode |

---

## 📁 Project Structure

```
appdvrv2/
├── Launch_DVR_Doctor.command      # 🚀 Root Finder double-click launcher
├── README.md                      # This documentation
└── rebuilt_app/                   # Main application root
    ├── Launch_DVR_Doctor.command  # App folder double-click launcher
    ├── run.sh                     # Automated environment runner
    ├── run_app.py                 # Core Python runner, path & hardkey manager
    ├── requirements.txt           # Python package requirements
    ├── .venv/                     # Pre-configured Python 3.12 virtual environment
    ├── data/                      # Isolated local storage & OpenCL GPU cache
    │   └── opencl-cache/
    ├── main.pyc                   # Target application compiled entry point
    └── PYZ.pyz_..._extracted/     # Extracted application packages (dvrdoctor)
```

---

## ⚙️ Environment Details

* **Python Version**: Python 3.12 (compiled bytecode target)
* **GUI Framework**: CustomTkinter / Tkinter (`python-tk@3.12` with Tcl/Tk 9.1)
* **Computer Vision**: OpenCV (`opencv-python`), NumPy, Pillow, ONNX Runtime
* **Cache & Storage**: Isolated to `./rebuilt_app/data/` (does not touch system folders)
