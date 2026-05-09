# 🚗 Dakar Auto Scraper & Dashboard

A modern Streamlit web application for scraping, analyzing, and visualizing vehicle listings (cars, motorcycles, rentals) from Dakar Auto.  
The project integrates web scraping, data cleaning, storage, and interactive dashboards in a single tool.

Acess on my app live: https://app-collection-data.streamlit.app/

---

## 📌 Features

### 🔎 Web Scraping
- Extracts vehicle listings from Dakar Auto website
- Supports multiple categories:
  - Cars
  - Motorcycles
  - Car rentals
- Collects:
  - Brand, model, year
  - Price, mileage (km)
  - Fuel type, gearbox
  - Owner, reference, address

---

### 🧹 Data Processing
- Automatic data cleaning:
  - Handling missing values
  - Standardizing text fields
  - Converting numeric values
  - Removing duplicates

---

### 📊 Interactive Dashboard
Built with Streamlit and Plotly:

- Price distribution
- Brand analysis
- Category breakdown
- Price vs mileage scatter plot
- Boxplots for price analysis
- Year distribution of vehicles

---

### 💾 Data Storage
- SQLite database storage
- CSV export and download
- Historical dataset support

---

### 🎨 UI/UX
- Modern dark dashboard design
- Custom Streamlit theme
- Responsive layout
- Sidebar navigation system

---

## 🛠️ Tech Stack

- Python
- Streamlit
- BeautifulSoup4
- Requests
- Pandas
- Plotly
- SQLite3
- Base64

---

## 📁 Project Structure

My_app/
│
├── app.py
├── image/
├── data/
├── dakar_auto_data.db
└── README.md


---

## 🚀 Installation

### Clone repository
```bash
git clone https://github.com/Ogoun09gerbad/App-Collection-Data.git
cd App-Collection-Data

#### Create virtual environment (optional)
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

streamlit run app.py
