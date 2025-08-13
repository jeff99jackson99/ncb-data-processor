# NCB Data Processor

A web-based application for processing New Car Business (NCB) data from Excel spreadsheets. This tool extracts and filters transaction data based on admin amounts, creating separate datasets for new business and cancellation/reinstatement transactions.

## 🌟 Features

- **Browser-based processing** - No installation required
- **Excel file support** - Works with .xlsx and .xls files
- **Automatic filtering** - Extracts records where sum of Admin 3, 4, 9, 10 amounts > 0
- **Dual dataset output** - Separates New Business from Cancellations/Reinstatements
- **Real-time statistics** - Shows processing results instantly
- **Downloadable results** - Exports filtered data as Excel files

## 🚀 Quick Start

### Option 1: Use GitHub Pages (Recommended)

1. Fork this repository
2. Go to Settings → Pages
3. Set Source to "Deploy from a branch"
4. Select "main" branch and "/ (root)" folder
5. Click Save
6. Your app will be available at: `https://[your-username].github.io/ncb-data-processor/`

### Option 2: Run Locally

1. Clone the repository:
```bash
git clone https://github.com/[your-username]/ncb-data-processor.git
```

2. Open `index.html` in your web browser

## 📊 How to Use

1. **Upload your Excel file** - Click the upload area or drag-and-drop your file
2. **Wait for processing** - The app will automatically process your data
3. **Review statistics** - Check the count of records processed
4. **Download results** - Click the download buttons to get your filtered datasets

## 📁 File Structure

```
ncb-data-processor/
│
├── index.html          # Main application file
├── README.md          # This file
└── LICENSE            # MIT License
```

## 🔧 Technical Details

### Input Requirements

The application expects Excel files with the following column types:

**Transaction Types:**
- NB (New Business)
- C (Cancellation)
- R (Reinstatement)

**Admin Columns:**
- Admin 3: Agent NCB or Agent NCB Fee
- Admin 4: Dealer NCB or Dealer NCB Fee
- Admin 9: Agent NCB Offset
- Admin 10: Dealer NCB Offset

### Dataset 1 (New Business) Output Columns

- Insurer
- Product Type
- Coverage Code
- Dealer Number
- Dealer Name
- Contract Number
- Contract Sale Date
- Transaction Date (Activation Date)
- Last Name
- Contract Term
- Admin 3-10 Labels and Amounts

### Dataset 2 (Cancellations/Reinstatements) Output Columns

- Insurer
- Product Type
- Coverage Code
- Dealer Number
- Dealer Name
- Contract Number
- Last Name
- Contract Sale Date
- Transaction Date (Cancellation/Reinstatement Date)
- Cancellation Reason
- Cancellation Factor
- Number Days in Force
- Admin 3-10 Labels and Amounts

## 🛠️ Technologies Used

- **HTML5** - Structure and layout
- **CSS3** - Styling with gradients and animations
- **JavaScript** - Application logic
- **SheetJS (xlsx)** - Excel file processing
- **CDN Libraries** - No local dependencies required

## 📋 Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Opera

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see below for details:

```
MIT License

Copyright (c) 2025 NCB Data Processor

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 🐛 Known Issues

- Large files (>50MB) may take longer to process
- Some older Excel formats may require conversion to .xlsx

## 📧 Support

For issues or questions, please create an issue in the GitHub repository.

## 🔄 Version History

- **v1.0.0** (2025-08-12) - Initial release
  - Basic NCB data processing
  - Excel import/export functionality
  - Web-based interface

## 🙏 Acknowledgments

- SheetJS team for the excellent xlsx library
- Contributors and testers

---

Made with ❤️ for NCB data processing