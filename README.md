# ecommerce-web-scraping-sort-projects
Web scraping scripts &amp; extracted datasets (HTML, APIs, Pandas)
# 🚀 Python Web Scraping & Data Extraction Portfolio

A collection of production-ready Python web scrapers designed to extract structured data from complex e-commerce platforms, multi-page directories, and hidden backend JSON APIs.

All extracted datasets are cleaned, validated, and formatted using **Pandas** and exported into ready-to-use CSV files.

---

## 📌 Projects & Datasets Included

### 1. AgriBegri E-Commerce Seed Catalog (`agribegri_real_data.csv`)
* **Source:** Agricultural E-Commerce Store
* **Extracted Fields:** Product Name, Brand/Company, Pack Size/Variants, MRP, Selling Price, SKU Code.
* **Key Challenge Handled:** Parsing dynamic product cards and nested packaging variations cleanly.

### 2. Refurbished Tech & Pricing Pipeline (`cashify_apis_data.csv` & `cashify_apple_p.csv`)
* **Source:** Cashify Platform (Hidden Backend APIs)
* **Extracted Fields:** Device Model, Buy Price, Original MRP, Discount Amount, Customer Rating, EMI Options, Available Stock.
* **Key Challenge Handled:** Reverse-engineering internal network JSON endpoints to bypass heavy front-end rendering for fast and reliable data extraction.

### 3. Laptop Directory Scraper (`product_first_project.csv`)
* **Source:** Tech Product Listing
* **Extracted Fields:** Model Name, Price ($), Hardware Specifications (Processor, RAM, SSD), Review Counts.
* **Key Challenge Handled:** Cleaning unstructured description strings and normalizing pricing columns into numeric data.

### 4. Multi-Page Pagination Crawler (`all_3_pages_quotes.csv`)
* **Source:** Multi-page Quotes Directory
* **Extracted Fields:** Quote Content, Author Name, Page Number.
* **Key Challenge Handled:** Automated pagination loops with robust error handling and request delays.

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3.x
* **Network & Requests:** `requests` (Headers & Session Management)
* **Data Processing & Cleaning:** `pandas`
* **Output Formats:** CSV, Excel, JSON

---

## ⚙️ How It Works

1. **Targeting:** Inspects network activity or HTML structure to locate target data.
2. **Extraction:** Sends headers-authenticated GET/POST requests with rate limiting.
3. **Cleaning:** Uses Pandas to remove duplicates, clean string noise, and format numeric values (Prices, Discounts).
4. **Export:** Generates clean, well-structured CSV/Excel sheets.

---

## 📬 Need Custom Web Scraping or Data Extraction?

I provide customized data extraction, web scraping, and automation solutions for businesses and individuals on Upwork.

* **Email:** thehistoryoffacts@gmail.com
* **GitHub:** [Anurag-Python-DAWC](https://github.com/Anurag-Python-DAWC)
