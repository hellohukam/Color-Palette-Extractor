# Color Palette Extractor Pro

A lightning-fast, offline tool to analyze images and extract their dominant color palettes using Octree quantization.

## Features
* **Bulk Processing:** Point it at a directory to process hundreds of images (`.jpg`, `.png`, `.webp`, etc.) automatically.
* **Custom Palette Sizes:** Choose exactly how many dominant colors you want to extract per image (from 1 to 256).
* **Fast Octree Quantization:** Uses PIL's optimized `quantize` method with thumbnail downscaling for instantaneous results.
* **Hex Code Export:** Outputs all extracted palettes in a clean, human-readable `extracted_palettes.txt` file containing exact HEX color codes.

## Usage
1. Open `ColorPaletteExtractor.exe`.
2. Select your `Images Directory`.
3. Set your desired `Palette Size` (e.g., 5).
4. Click **EXTRACT PALETTES**.
5. Check `extracted_palettes.txt` in your target directory!
