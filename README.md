# CPCA EV Sales Data Fetcher and Plotter

A Python script that fetches and visualizes Electric Vehicle (EV) sales data from the China Passenger Car Association (CPCA).

## Overview

This script provides tools to:
- Fetch CPCA New Energy Vehicle (NEV) sales data
- Generate multiple types of visualizations
- Display summary statistics
- Export data to CSV format

## Features

- **Multiple Plot Types**:
  - Monthly sales trends (retail and wholesale)
  - Month-over-month growth rates
  - Cumulative sales over time

- **Data Sources**:
  - Sample data based on publicly reported CPCA statistics
  - Extensible architecture for web scraping integration
  - Ready for API integration when available

- **Rich Visualizations**:
  - High-quality PNG exports (300 DPI)
  - Professional styling with clear labeling
  - Annotations for key data points

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)

### Setup

1. Clone or download this repository

2. Install required dependencies:

```bash
pip install -r requirements.txt
```

## Usage

### Basic Usage

Generate all plots with sample data:

```bash
python cpca_ev_sales.py
```

This will create three PNG files in the current directory:
- `ev_monthly_sales.png` - Monthly sales trends
- `ev_growth_comparison.png` - Month-over-month growth rates
- `ev_cumulative_sales.png` - Cumulative sales

### Command Line Options

```bash
# Generate specific plot type
python cpca_ev_sales.py --plot-type monthly
python cpca_ev_sales.py --plot-type growth
python cpca_ev_sales.py --plot-type cumulative

# Save plots to specific directory
python cpca_ev_sales.py --output-dir ./plots

# Display statistics only (no plots)
python cpca_ev_sales.py --stats-only

# Save data to CSV
python cpca_ev_sales.py --save-data ev_sales_data.csv

# Combine options
python cpca_ev_sales.py --plot-type monthly --output-dir ./output --save-data data.csv
```

### View Help

```bash
python cpca_ev_sales.py --help
```

## Output Examples

### Monthly Sales Plot
Shows retail and wholesale NEV sales trends over time with peak annotations.

### Growth Comparison Plot
Displays month-over-month growth rates for both retail and wholesale sales.

### Cumulative Sales Plot
Visualizes the yearly accumulation of NEV sales.

### Summary Statistics
Example output:
```
============================================================
CPCA EV Sales Summary Statistics
============================================================

Retail Sales:
  Total:   10,378,000 units (10.38M)
  Average: 864,833 units/month
  Peak:    1,380,000 units

Wholesale:
  Total:   10,790,000 units (10.79M)
  Average: 899,167 units/month
  Peak:    1,420,000 units

============================================================
```

## Data Sources

### Current Implementation
The script currently uses sample data based on publicly reported CPCA statistics from various sources:
- CnEVPost reports
- MarkLines Automotive Industry Portal
- Trading Economics

### Sample Data Period
- **Time Range**: January 2024 - December 2024
- **Metrics**: NEV retail sales and wholesale figures
- **Data Points**: Monthly aggregates

### Future Enhancements
The script is designed to be extensible and can be enhanced to:
- Scrape data from public news sources reporting CPCA data
- Integrate with paid data APIs (Trading Economics, MarkLines)
- Connect to official CPCA data sources when available

## Understanding the Data

### NEV (New Energy Vehicle)
In China, NEVs include:
- Battery Electric Vehicles (BEV)
- Plug-in Hybrid Electric Vehicles (PHEV)
- Fuel Cell Electric Vehicles (FCEV)

### Retail vs Wholesale
- **Retail Sales**: Vehicles sold to end customers
- **Wholesale**: Vehicles delivered to dealers

## Project Structure

```
.
├── cpca_ev_sales.py      # Main script
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

## Dependencies

- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization
- **requests**: HTTP library for web scraping
- **beautifulsoup4**: HTML parsing
- **numpy**: Numerical operations
- **lxml**: XML/HTML parser

## Troubleshooting

### Import Errors
If you encounter import errors, ensure all dependencies are installed:
```bash
pip install -r requirements.txt --upgrade
```

### Plot Not Displaying
The script saves plots to files. Check the output directory for PNG files.

### Permission Errors
Ensure you have write permissions in the output directory.

## Contributing

To extend this script:

1. **Add New Data Sources**: Implement new methods in `CPCADataFetcher` class
2. **Add New Visualizations**: Create new methods in `EVSalesPlotter` class
3. **Improve Data Parsing**: Enhance web scraping capabilities

## License

This project is provided as-is for educational and research purposes.

## Disclaimer

This script uses publicly available data for demonstration purposes. For commercial use or official statistics, please refer to:
- Official CPCA website: http://www.cpcaauto.com/
- Licensed data providers (MarkLines, Trading Economics)

## References

- China Passenger Car Association (CPCA): http://www.cpcaauto.com/
- CnEVPost: https://cnevpost.com/
- MarkLines Automotive Industry Portal: https://www.marklines.com/

## Author

Created by Claude for data analysis and visualization purposes.

## Version

Version 1.0.0 - Initial release (2025-11-12)
