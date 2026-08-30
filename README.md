# Color Palette Extractor Pro

[![GitHub Release](https://img.shields.io/github/v/release/hellohukam/Color-Palette-Extractor?color=9b59b6&logo=github)](https://github.com/hellohukam/Color-Palette-Extractor/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue.svg)](https://github.com/hellohukam/Color-Palette-Extractor/releases)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

A high-speed, offline Windows desktop utility for designers, artists, and developers to extract dominant color palettes and HEX codes in bulk from images using Octree quantization.

---

## Key Features

- **Bulk Image Processing**: Batch process directories containing hundreds of images (`.jpg`, `.jpeg`, `.png`, `.webp`, `.bmp`).
- **Octree Color Quantization**: Employs optimized Octree color quantization with automatic thumbnail downscaling for instantaneous color clustering.
- **Custom Palette Resolution**: Select between 1 and 256 dominant colors per image.
- **Structured HEX Code Export**: Generates clean, human-readable `extracted_palettes.txt` files containing exact HEX triplets (`#RRGGBB`).
- **Responsive Dark GUI**: Built with Tkinter featuring live progress tracking and cancel controls.
- **Standalone Binary**: Zero installation — runs natively on 64-bit Windows without needing Python.

---

## Quick Start (Pre-built Binary)

1. Download `ColorPaletteExtractor.exe` from the [Releases](https://github.com/hellohukam/Color-Palette-Extractor/releases) tab.
2. Run `ColorPaletteExtractor.exe`.
3. Select your **Images Directory**.
4. Choose your desired **Palette Size** (e.g., 5 or 8 colors).
5. Click **EXTRACT PALETTES**.
6. Open `extracted_palettes.txt` generated in your selected directory.

---

## Running from Source

### Prerequisites
- Python 3.10+
- Pillow (PIL)

### Installation

```bash
# Clone the repository
git clone https://github.com/hellohukam/Color-Palette-Extractor.git
cd Color-Palette-Extractor

# Install dependencies
pip install pillow pyinstaller
```

### Run Application
```bash
python src/main.py
```

---

## Building Standalone Executable

To compile into a standalone `.exe` using PyInstaller:

```bash
pyinstaller ColorPaletteExtractor.spec
```

The executable will be located in the `dist/` directory.

---

## Technical Architecture

- **GUI Framework**: Tkinter / TTK
- **Color Quantization Engine**: Pillow (PIL)
- **Packager**: PyInstaller

---

## License & Author

Developed and maintained by [hellohukam](https://github.com/hellohukam). Released under the MIT License.
