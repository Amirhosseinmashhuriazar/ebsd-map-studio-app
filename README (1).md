# 🔬 EBSD Map Studio

A web app for EBSD orientation maps from Oxford/HKL `.ctf` files.

**👉 Open the app: [ebsd-map-studio.streamlit.app](https://ebsd-map-studio.streamlit.app)**

![EBSD Map Studio](preview.png)

## What it does
- IPF-X, IPF-Y and IPF-Z maps with phase-specific colouring
- Phase maps with phase fractions and band contrast overlay
- KAM maps (first neighbours, same phase only) and a mean KAM table for each phase
- GND density estimate from KAM
- Optional zero-solution correction
- Figure export as PNG, TIFF, PDF or SVG

## How to use
1. Open the app.
2. Upload a `.ctf` file.
3. Choose a map type and settings in the left panel.
4. Download the figure or the KAM table.

Your file is only used during your session and is not saved.

## Author
**Amirhossein Mashhuriazar**, PhD Researcher, University of Waterloo (Multi-Scale Additive Manufacturing Lab)
[LinkedIn](https://www.linkedin.com/in/amirhossein-mashhuriazar)

Built with [orix](https://github.com/pyxem/orix), NumPy, Matplotlib and Streamlit.
