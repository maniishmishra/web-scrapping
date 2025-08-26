Web Scraping for Listed Companies in Python
📌 Project Overview

This project demonstrates how to automate financial data collection using web scraping techniques in Python. It focuses on extracting structured information about publicly listed companies from stock exchange websites and financial portals. By leveraging Python libraries, the project collects data such as company names, stock codes, market capitalization, price-to-earnings ratios, and share prices, and organizes them into a usable format for analysis.

The goal is to provide analysts, researchers, and investors with an efficient way to track and analyze company information without relying solely on manual searches or paid third-party tools.

⚙️ Features

Extracts real-time company data from stock exchange or financial websites.

Supports scraping of key metrics like:

Company name & stock code

Current share price

Market capitalization

P/E ratio, dividend yield, etc.

Data cleaning and structuring with pandas.

Export results to CSV/Excel or databases.

Supports dynamic content scraping with Selenium (optional).

Can be scheduled for automated daily/weekly updates.

Extendable with data visualization (matplotlib/plotly).

🛠️ Tech Stack

Language: Python 3.x

Libraries Used:

requests – HTTP requests

BeautifulSoup4 – HTML parsing

pandas – Data manipulation & storage

selenium (optional) – Handling dynamic content

matplotlib/plotly (optional) – Visualization

🚀 Installation & Setup

Clone this repository:

git clone https://github.com/your-username/listed-companies-scraper.git
cd listed-companies-scraper


Create and activate a virtual environment (recommended):

python -m venv venv
source venv/bin/activate    # On macOS/Linux  
venv\Scripts\activate       # On Windows


Install dependencies:

pip install -r requirements.txt


Run the Jupyter Notebook:

jupyter notebook


Open web_scrapping_practice.ipynb to explore the project.

📊 Usage

Modify the target URL in the notebook/script to the financial site of your choice.

Run the scraper to fetch data.

Export results into CSV/Excel for further analysis.

Extend with visualization scripts for trend analysis.

⚠️ Disclaimer

This project is intended for educational and research purposes only. When scraping data, please ensure compliance with the website’s terms of service and applicable laws.

📈 Future Enhancements

Integration with APIs for hybrid data collection.

Development of a real-time dashboard.

Enhanced data visualization and analytics.

Deployment as a web app with Flask/Django.

👨‍💻 Author

Developed by [Manish Kumar Mishra]
📧 Contact: maniishmishra10@gmail.com
