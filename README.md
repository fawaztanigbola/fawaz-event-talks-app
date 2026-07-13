# 📊 BigQuery Release Notes Dashboard & X (Twitter) Broadcaster

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg?style=flat-square)](https://www.python.org/)
[![Flask Version](https://img.shields.io/badge/flask-2.0%2B-green.svg?style=flat-square)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/license-MIT-orange.svg?style=flat-square)](#-license--authors)
[![Platform](https://img.shields.io/badge/platform-web-lightgrey.svg?style=flat-square)](#)

A premium, modern web dashboard built with a **Python Flask** backend and a **vanilla HTML/CSS/JavaScript** frontend. It automatically parses the live Google Cloud BigQuery release notes Atom feed, decomposes compound daily updates into granular records, and provides an interactive interface to search, filter, and instantly draft optimized posts for X (formerly Twitter) with real-time character counting and one-click redirection.

---

## 🚀 Key Features

* **Granular Feed Decomposition:** Automatically splits compound daily releases (grouped under header boundaries in the XML feed) into distinct, category-mapped card records.
* **Modern Glowing Dark Theme:** Aesthetic glassmorphic dashboard styled with responsive grids, interactive element hover effects, and category-accented glows.
* **Smart Search & Filters:** Perform real-time full-text searches across updates or isolate entries by category (Features, Announcements, Deprecated, and others).
* **X/Twitter Broadcasting Composer:**
  * **Precision URL Metrics:** Auto-counts URLs as exactly 23 characters (conforming to X's real-time link parser).
  * **Intelligent Truncation:** Truncates description texts to fit within the 280-character limit while preserving custom hashtags (`#BigQuery #GoogleCloud`) and the reference link.
  * **SVG Character Counter:** Dynamic circular progress ring that changes colors (Blue ➔ Amber ➔ Red) as you reach character limits.
  * **Actions:** Quick-copy text to your clipboard or redirect to `x.com` with pre-filled intent strings.
* **Feed Synchronization Monitor:** Showcases total items cached, connection status, and last refreshed timestamp.
* **High-Fidelity Skeleton Screen Loader:** Renders CSS animation shimmers during background requests for smoother transitions.

---

## 🛠️ Tech Stack

| Layer | Technology | Description |
| :--- | :--- | :--- |
| **Backend** | [Python 3](https://www.python.org/) | Core runtime environment |
| **Framework** | [Flask](https://flask.palletsprojects.com/) | Lightweight WSGI web application framework |
| **Parsing** | [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/) & `xml.etree.ElementTree` | HTML and XML feed parsing and decomposition |
| **Frontend** | Vanilla HTML5 / CSS3 / ES6+ JavaScript | Responsive UI, glassmorphism, and state management |
| **Icons** | [Lucide Icons](https://lucide.dev/) | Clean, modern SVG icon set |
| **Typography** | Google Fonts | Plus Jakarta Sans, Inter, and JetBrains Mono |

---

## 📂 Project Structure

```text
📁 fawaz-event-talks-app/
├── 📁 static/
│   ├── 📁 css/
│   │   └── 📄 style.css       # Layout styles, glassmorphism, & animations
│   └── 📁 js/
│       └── 📄 app.js          # State handling, filtering, & Twitter formatting
├── 📁 templates/
│   └── 📄 index.html          # Semantic HTML template container
├── 📄 .gitignore              # Files/folders excluded from Git tracking
├── 📄 app.py                  # Flask backend server & XML feed scraper/parser
└── 📄 README.md               # Project overview & running instructions
```

---

## ⚙️ Setup & Local Installation

### Prerequisites
Make sure you have **Python 3.8+** installed on your system.

### 1. Clone the Repository
```bash
git clone https://github.com/fawaztanigbola/fawaz-event-talks-app.git
cd fawaz-event-talks-app
```

### 2. Create a Virtual Environment (Recommended)
```bash
# Create virtual environment
python -m venv venv

# Activate on macOS/Linux
source venv/bin/activate

# Activate on Windows
venv\Scripts\activate
```

### 3. Install Dependencies
Install Flask and BeautifulSoup4 using pip:
```bash
pip install flask beautifulsoup4
```

### 4. Run the Application
Start the local Flask development server:
```bash
python app.py
```

By default, the server will start on `http://127.0.0.1:5000`.

---

## 💡 Usage & Quick Start

1. **Access the Dashboard**: Open your browser and navigate to `http://127.0.0.1:5000`.
2. **Explore Release Notes**: The application automatically fetches the latest BigQuery release notes. You can search for specific keywords using the search bar or filter by categories (e.g., *Features*, *Announcements*, *Deprecations*).
3. **Draft a Tweet**:
   * Click on any release card to load it into the **X/Twitter Broadcasting Composer**.
   * The composer will automatically format the text, append relevant hashtags (`#BigQuery #GoogleCloud`), and include the source link.
   * If the text exceeds the 280-character limit, the composer will intelligently truncate the description while keeping the link and hashtags intact.
4. **Publish**: Click **Share on X** to open a pre-filled tweet composition window on X.com, or click **Copy** to save the text to your clipboard.

### Feed Parsing Logic (Under the Hood)
The backend parses the Google Cloud BigQuery Atom feed (`https://docs.cloud.google.com/feeds/bigquery-release-notes.xml`). Since Google often groups multiple updates under a single day's entry, `app.py` splits these entries using `<h3>` header boundaries:

```python
# Segmenting compound updates by h3 headers
for h3 in headers:
    item_type = h3.get_text().strip()
    # ... extracts sibling elements until the next h3 tag ...
    entries.append({
        "id": f"update-{item_id}",
        "type": item_type.capitalize(),
        "date": date_str,
        "html": html_content,
        "text": text_content,
        "link": link_href,
        "links_in_content": links_in_content
    })
```

---

## 📜 License & Authors

Developed by **Fawaz Tanigbola** with the assistance of pair programmer **Antigravity**.

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details (or feel free to use it under standard open-source terms). Contributions, issues, and feature requests are welcome!