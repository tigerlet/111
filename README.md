# Chinese Character Glyph Triangulation Lab

A web-based application for visualizing and triangulating Chinese character glyphs using Canvas 2D.

## Features

- **Glyph Parsing**: Parse Chinese character glyphs from TrueType/OpenType fonts
- **Contour Extraction**: Extract outer contours and inner holes from glyph paths
- **Polygon Triangulation**: Perform constrained triangulation using the Earcut algorithm
- **Visualization Modes**:
  - Original Contour mode
  - Direction Detection mode  
  - Triangulation Grid mode
- **Data Export**: Export triangulation data as JSON
- **Interactive UI**: Real-time preview with step-by-step algorithm visualization

## Technologies Used

- **HTML5 Canvas 2D** - Rendering engine
- **Earcut** - Polygon triangulation algorithm
- **OpenType.js** - Font parsing library
- **Tailwind CSS** - UI styling
- **Font Awesome** - Icons

## Getting Started

### Prerequisites

A modern web browser with JavaScript enabled.

### Installation

No installation required. Simply open `font2tri_good.html` in your web browser.

### Usage

1. **Upload Font**: Click the file input to select a TTF or OTF font file containing Chinese characters
2. **Input Character**: Type a single Chinese character in the input field
3. **Generate**: Click the "生成" (Generate) button to process the character
4. **View Modes**: Select different render modes from the dropdown:
   - **原始轮廓** (Original): Shows the raw glyph contours
   - **方向检测** (Direction): Shows contour direction visualization
   - **三角化网格** (Triangulation): Shows the triangulated mesh
5. **Export**: Click the export button to download the triangulation data as JSON

## Algorithm Steps

1. **Contour Generation**: Parse font glyphs and extract contour points
2. **Topology Construction**: Identify outer contours and inner holes using signed area calculation
3. **Constrained Triangulation**: Apply Earcut algorithm with hole handling
4. **Result Rendering**: Draw the triangulated mesh using Canvas 2D

## Project Structure

```
├── font2tri_good.html    # Main application file
├── simkai.ttf            # Sample font file (KaiTi)
└── README.md             # This documentation
```

## License

This project is open source and available for educational purposes.

## Author

Yuming Xu

---


## Acknowledgments

- [Earcut](https://github.com/mapbox/earcut) - Fast polygon triangulation
- [OpenType.js](https://github.com/opentypejs/opentype.js) - Font parsing library
- [Tailwind CSS](https://tailwindcss.com/) - CSS framework
- [Font Awesome](https://fontawesome.com/) - Icon library
