README.md
Project Name
Guizhou Moutai 2022-2024 Financial Indicator Analysis (Based on Python)
Project Background
This project is developed to complete the requirements of Track 2 in the ACC102 Course Mini Assignment. It calculates core financial indicators and visualizes results using Python, based on Guizhou Moutai’s 2022-2024 annual reports (Consolidated Balance Sheet and Consolidated Income Statement). The goal is to evaluate Moutai’s profitability, liquidity, capital stability, and investment value.

Data Sources：

Moutai (2022) Moutai 2022 Annual Report. Available at: 

https://file.finance.sina.com.cn/211.154.219.97:9494/MRGG/CNSESH\_STOCK/2023/2023-3/2023-03-31/8941228.PDF .  

Moutai (2023) Moutai 2023 Annual Report. Available at: 

https://file.finance.sina.com.cn/211.154.219.97:9494/MRGG/CNSESH\_STOCK/2024/2024-4/2024-04-03/9941077.PDF.  

Moutai (2024) Moutai 2024 Annual Report. Available at: 

https://file.finance.sina.com.cn/211.154.219.97:9494/MRGG/CNSESH\_STOCK/2025/2025-4/2025-04-03/10845840.PDF.
Project Structure
plaintext
├── Moutai2022-2024Annual Report Consolidated Balance Sheet.xlsx  # Moutai's consolidated balance sheet
├── Moutai2022-2024Annual Report Consolidated Income Statement.xlsx  # Moutai's consolidated income statement
├── main.py  # Core analysis code (data reading, indicator calculation, visualization)
└── README.md  # Project documentation
Dependencies
Install the required Python libraries with the following command:
bash
运行
pip install pandas matplotlib openpyxl
Core Functions

1. Data Reading \& Validation
Reads only 2 Excel files (balance sheet and income statement) to avoid redundant operations.
Automatically extracts 12 types of core financial data (e.g., net profit attributable to parent, total assets, revenue).
Outputs data validation results to ensure the accuracy of raw data.
2. Financial Indicator Calculation
Profitability Indicators
ROA (Return on Assets): Net profit attributable to parent / Total assets × 100%
ROE (Return on Equity): Net profit attributable to parent / Equity attributable to parent owners × 100%
Asset Turnover: Revenue / Total assets
Net Profit Margin: Net profit attributable to parent / Revenue × 100%
Gross Profit Margin: (Revenue - Cost of sales) / Revenue × 100%
Liquidity Indicators
Current Ratio: Current assets / Current liabilities
Quick Ratio: (Current assets - Inventory) / Current liabilities
Cash Ratio: Cash and cash equivalents / Current liabilities
Capital Stability Indicator
Gearing (Debt-to-Asset Ratio): Total liabilities / Total assets
Investment Value Indicators
P/E Ratio (Price-to-Earnings Ratio): Stock price (April 19) / Diluted EPS
EPS (Earnings Per Share): Directly extracted from the income statement
3. Visualization
Uses a unified plot\_chart() function to generate 11 professional trend line charts.
All charts include:
Clear markers (red dots) and trend lines (blue, 2.5pt width).
Data labels (displayed above markers, no overflow).
Standardized titles, axes, and grid lines (transparency: 30%).
Chinese font support (to avoid garbled text).
How to Run
Place the two Excel files (balance sheet and income statement) in the same folder as main.py.
Install the required dependencies using the command provided in the "Dependencies" section.
Run main.py with Python:
bash
运行
python main.py
View results:
Data validation and indicator calculations will be printed in the console.
Trend line charts will pop up sequentially (close one to view the next).

