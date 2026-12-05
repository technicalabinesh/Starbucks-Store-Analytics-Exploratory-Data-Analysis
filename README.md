# ☕ Starbucks Store Analytics — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview
This repository contains a comprehensive **Exploratory Data Analysis (EDA)** of Starbucks store locations worldwide (`starbucks.csv`). The goal of this project is to uncover geographic distribution patterns, ownership structures, market saturation, and regional expansion trends to support data-driven business decisions.

---

## 🎯 Key Objectives
* **Data Cleaning & Preprocessing:** Handle missing values, standardize geographic fields (countries, states/provinces, cities), and validate coordinate data.
* **Global & Regional Distribution:** Identify top countries, regions, and cities with the highest concentration of Starbucks stores.
* **Ownership Model Analysis:** Examine the breakdown of store ownership types (e.g., *Company-Owned*, *Licensed*, *Joint Venture*, *Franchise*) across different markets.
* **Spatial & Density Insights:** Visualize store clustering and market penetration patterns.

---

## 📂 Repository Structure
```text
Starbucks-Store-Analytics-Exploratory-Data-Analysis/
│
├── starbucks.csv          # Raw dataset containing global Starbucks store details
├── starbucks_eda.ipynb    # Jupyter Notebook with data cleaning, analysis, and visualizations
├── README.md              # Project documentation
└── LICENSE                # MIT License
```

---

## 📊 Dataset Overview
The `starbucks.csv` dataset captures store-level attributes across global locations, including:
* **Store Identifiers:** Store Number, Store Name, Brand
* **Ownership Details:** Ownership Type (`Company Owned`, `Licensed`, `Joint Venture`, `Franchise`)
* **Geographic Information:** Street Address, City, State/Province, Country, Postcode, Timezone
* **Coordinates:** Latitude and Longitude

---

## 🛠️ Tech Stack & Libraries
* **Language:** Python
* **Environment:** Jupyter Notebook
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`, `plotly`

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/technicalabinesh/Starbucks-Store-Analytics-Exploratory-Data-Analysis.git](https://github.com/technicalabinesh/Starbucks-Store-Analytics-Exploratory-Data-Analysis.git)
cd Starbucks-Store-Analytics-Exploratory-Data-Analysis
```

### 2. Install Dependencies
Make sure you have Python installed, then install the required libraries:
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Run the Notebook
Launch Jupyter Notebook and open `starbucks_eda.ipynb`:
```bash
jupyter notebook starbucks_eda.ipynb
```

---

## 🔍 Key Findings & Insights
* **Market Dominance:** North America (particularly the United States) and East Asia account for the largest share of global store locations.
* **Ownership Strategy:** Domestic markets rely heavily on **Company-Owned** stores, whereas international expansion frequently leverages **Licensed** and **Joint Venture** models.
* **Urban Concentration:** Store density is heavily concentrated in major metropolitan hubs and high-footfall commercial zones.

---

## 📈 Future Improvements
* Build an interactive **Power BI** or **Streamlit** dashboard for dynamic country-by-country filtering.
* Integrate population and GDP datasets to calculate **stores per capita** and identify underserved markets for expansion.
* Apply geospatial clustering (e.g., K-Means or DBSCAN) to analyze store cannibalization in dense cities.

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to fork this repository and submit a pull request.

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## 👤 Author
**Abinesh M**  
* GitHub: [@technicalabinesh](https://github.com/technicalabinesh)
