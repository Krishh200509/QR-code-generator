# Custom QR Code Generator

A lightweight command-line QR code generator built with **Python**, **`qrcode`**, and **Pillow**. It lets you turn any URL or text into a clean, scannable QR code with custom foreground and background colors, then saves it directly as a PNG image.

---

## Features

- **Interactive Command-Line Workflow:** Guides you step-by-step through entering the link, choosing colors, and naming the output file—no command-line flags or config files required.
- **Custom Color Styling:** Customize both the QR code pattern (`fill_color`) and the background (`back_color`) to match your brand, theme, or design.
- **Crisp, Scannable Output:** Uses a structured QR configuration (`version=1`, `box_size=5`, `border=5`) with a clear quiet zone around the edges for reliable scanning.
- **Instant PNG Export:** Automatically saves your generated QR code as a high-clarity `<file_name>.png` image in your working directory.
- **Minimal & Lightweight:** Runs locally with just two external Python packages and zero API keys or internet connection required.

---

## Requirements & Downloads

Make sure you have the following installed before running the project:

1. **Python 3.x**
   - Download from the official website: [python.org/downloads](https://www.python.org/downloads/)
   - Verify your installation in the terminal:
     ```bash
     python --version
     ```
2. **Git** *(optional, for cloning the repo)*
   - Download from: [git-scm.com/downloads](https://git-scm.com/downloads)
3. **Required Python Libraries:**
   - [`qrcode`](https://pypi.org/project/qrcode/) — Generates the QR code matrix.
   - [`Pillow`](https://pypi.org/project/pillow/) — Renders the QR code and exports it as a `.png` image.

---

## Installation

### 1. Download the Project

**Option A: Clone with Git**
```bash
git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
cd <your-repo-name>
