# Jsonspread

A VS Code extension that displays and edits JSON arrays of objects in a spreadsheet-like interface.

## Overview

Jsonspread transforms JSON arrays into an intuitive spreadsheet view, making it easy to visualize and edit structured data directly within VS Code.

## Features

### 📊 Spreadsheet View
- Display JSON arrays of objects in a familiar spreadsheet layout
- Each object becomes a row, properties become columns

### ✏️ Cell Editing
- **Single cell editing**: Click any cell to edit its content
- **Multi-cell selection**: 
  - Shift + Click to select a range
  - Click and drag to select multiple cells
- **Batch editing**: Edit multiple selected cells at once

### 🔄 Sorting
- Sort data by single or multiple columns
- Support for ascending/descending sort order
- Multi-key sorting for complex data organization

### ➕➖ Row & Column Operations
- **Insert**: Add new rows or columns at any position
- **Delete**: Remove unwanted rows or columns
- **Move**: Reorder rows and columns via drag-and-drop
- **Replace**: Swap content between cells or ranges

### 🔍 Filtering
- Filter rows based on cell content
- Show/hide data matching specific criteria
- Quick search across all columns

## Use Cases

- Edit configuration files with array data
- Manage JSON datasets
- Quick data manipulation without external tools
- Review and modify API response data

## Installation

```bash
# Search for "Jsonspread" in VS Code Extensions
# Or install via command line
code --install-extension jsonspread
```

## Usage

1. Open a JSON file containing an array of objects
2. Right-click in the editor and select "Open with Jsonspread"
3. Edit your data in the spreadsheet view
4. Changes are automatically synced back to JSON

## Requirements

- VS Code 1.80.0 or higher
- JSON files with array structure: `[{...}, {...}, ...]`

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## License

MIT

---

**Note**: This extension works best with well-formatted JSON files containing arrays of objects with consistent properties.