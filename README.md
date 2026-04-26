# Webscraping Beginner

A beginner-friendly introduction to web scraping with Python. This project uses
[BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) and
[Requests](https://requests.readthedocs.io/) inside a Jupyter Notebook to parse
HTML — first from a local file and then from a real website — and save the
results to a CSV file.

---

## What's Inside

- **`Web_scrape_beginner.ipynb`** – Step-by-step notebook covering:
  - Parsing a local HTML file (`simple.html`) to extract headlines and summaries
  - Fetching and parsing a live webpage with `requests` + `BeautifulSoup`
  - Iterating over multiple elements with `find_all`
  - Exporting scraped data to a CSV file
- **`simple.html`** – A minimal sample HTML page used for local parsing practice
- **`cms_scrape.csv`** – Sample output CSV produced by the notebook

---

## Getting Started

### Prerequisites

| Tool | Version |
|------|---------|
| Python | 3.8 or newer |
| Jupyter Notebook or JupyterLab | any recent version |

### Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/Eashana/Webscraping_beginner.git
   cd Webscraping_beginner
   ```

2. **Create and activate a virtual environment** *(recommended)*

   ```bash
   # macOS / Linux
   python3 -m venv venv
   source venv/bin/activate

   # Windows
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**

   There is no `requirements.txt` yet, so install the packages manually:

   ```bash
   pip install requests beautifulsoup4 lxml
   ```

   > **Optional (future projects):** When you move beyond static pages to
   > JavaScript-rendered sites, install Selenium and a CSV/data-analysis library:
   > ```bash
   > pip install selenium pandas
   > ```

---

## How to Run the Notebook

### Jupyter Notebook (classic)

```bash
jupyter notebook Web_scrape_beginner.ipynb
```

### JupyterLab

```bash
jupyter lab Web_scrape_beginner.ipynb
```

Both commands open the notebook in your browser. Run cells with
**Shift + Enter** or use **Run → Run All Cells** from the menu.

---

## Project Structure

```
Webscraping_beginner/
├── Web_scrape_beginner.ipynb   # Main tutorial notebook
├── simple.html                 # Sample local HTML for parsing practice
└── cms_scrape.csv              # Example CSV output from the scraper
```

---

## Notes on Responsible Scraping

Before scraping any website, please keep these guidelines in mind:

- **Check `robots.txt`** – Visit `https://<site>/robots.txt` to see which paths
  the site owner allows bots to access. Respect any `Disallow` rules.
- **Read the Terms of Service** – Many sites prohibit automated scraping in
  their ToS. Always verify before you scrape.
- **Rate limiting** – Add delays between requests (e.g., `time.sleep(1)`) to
  avoid overloading servers.
- **Identify yourself** – Consider setting a descriptive `User-Agent` header so
  site owners can contact you if needed.
- **Use APIs when available** – If a website offers a public API, prefer it over
  scraping raw HTML.

---

## License

No license specified yet.
