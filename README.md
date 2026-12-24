# 📊 Table Extractor

Turn web pages, search results, and PDFs (including scanned PDFs) into clean **CSV** and **Excel** tables using Google Gemini.

![Table Extractor Demo](demo.gif)

---

## ✨ Features

- **3 Input Sources:**
  - **Web address:** Paste any URL to scrape and extract structured data.
  - **Search a topic:** Search DuckDuckGo directly inside the app, pick a result, and extract its table.
  - **PDF file:** Upload digital or scanned PDFs (processes up to 20 pages, 4 pages per batch).
- **Custom Extraction Rules:** Describe the exact columns you want in plain English.
- **Structured & Consistent Output:** Uses Gemini structured JSON output (`Table` schema) so columns stay aligned across multi-part pages and PDFs.
- **Excel Formula Safety:** Escapes values starting with `=` or `@` to prevent spreadsheet formula injection.
- **One-Click Export:** Preview results in the app and download as **`table.csv`** or **`table.xlsx`**.
- **Password Protected:** Simple password gate via Streamlit secrets.

---

## 🛠️ Tech Stack

- [Streamlit](https://streamlit.io/) — Web UI
- [Google GenAI SDK](https://pypi.org/project/google-genai/) — Gemini structured extraction
- [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/) & [html2text](https://github.com/Alir3z4/html2text) — Web page parsing
- [ddgs](https://pypi.org/project/ddgs/) — DuckDuckGo search
- [pypdf](https://pypdf.readthedocs.io/) — PDF splitting & reading
- [pandas](https://pandas.pydata.org/) & [Pydantic](https://docs.pydantic.dev/) — Table formatting & validation

---

## 🚀 Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME
```

### 2. Install dependencies

```bash
pip install streamlit pandas requests beautifulsoup4 html2text ddgs google-genai pydantic pypdf openpyxl
```

### 3. Add your secrets

Create a file at `.streamlit/secrets.toml` and add your Gemini API key and app password:

```toml
GEMINI_API_KEY = "your-google-gemini-api-key"
APP_PASSWORD = "your-chosen-password"
```

### 4. Start the app

```bash
streamlit run app.py
```

*(Replace `app.py` with the filename of your Python script if it has a different name.)*

---

## 📖 How to Use

1. Enter the **Password** configured in your secrets.
2. Choose a **Source**:
   - **Web address:** Enter a URL starting with `http://` or `https://`.
   - **Search a topic:** Type a query, click **Search**, and select a page from the dropdown.
   - **PDF file:** Upload a `.pdf` file.
3. Describe **What should be extracted?** (for example: `All books with Title, Price, Availability`).
4. Click **Extract table**.
5. Review the preview table and click **Download CSV** or **Download Excel**.

---

## ⚠️ Notes & Limits

- **Web pages:** Sites that require JavaScript/login to render text may return too little text. Very long pages are capped at the first 90,000 characters (3 chunks).
- **PDF files:** Reads up to the first 20 pages per file.
- **Accuracy:** Always verify extracted rows against the original source before sharing or delivering.
