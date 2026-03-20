# 🔍 SatyaVichar — Fake News Detection Platform

**SatyaVichar** ("Truth Thought" in Hindi) is an AI-powered platform that detects whether a given news article is **real or fake**. It uses Machine Learning to analyze text and tell you if the news can be trusted.

> 🏆 **Won 1st Prize** at the CMRTC Hackathon, Hyderabad.

---

## 💡 How It Works (In Simple Words)

1. **You paste a news article** — copy any news text and paste it into the app.
2. **The app cleans the text** — it removes URLs, special characters, numbers, and unnecessary formatting to get clean text.
3. **It converts text to numbers** — using a technique called **TF-IDF** (Term Frequency–Inverse Document Frequency), which measures how important each word is in the article compared to thousands of other articles.
4. **The ML model predicts** — a trained **Decision Tree Classifier** analyzes the word patterns and classifies the news as either **"Fake News"** or **"Not Fake"**.
5. **You see the result** — the app instantly tells you whether the news is likely real or fake.

### What is TF-IDF?
Think of it like this: if a word appears a lot in one article but rarely in other articles, it's probably an important word for that specific article. TF-IDF scores each word based on this idea, creating a numerical "fingerprint" of the article.

### What is a Decision Tree?
It's like a flowchart of yes/no questions. The model asks things like "Does this article contain word X with a high score?" → Yes/No → "Does it contain word Y?" → and so on, until it reaches a final decision: Fake or Real.

---

## 🗂️ Project Structure

```
SatyaVichar/
│
├── SatyaVichar/
│   ├── app.py                # Main Flask server — handles routes and API
│   ├── dataextract.py        # ML model — trains Decision Tree on Fake/True data
│   ├── Fake.csv              # Dataset of ~23,000 fake news articles
│   ├── True.csv              # Dataset of ~21,000 real news articles
│   │
│   ├── static/               # Frontend assets
│   │   ├── app.js            # JavaScript — sends news text to backend, shows result
│   │   ├── style.css         # Styling for the chat/analysis page
│   │   ├── stylesEX.css      # Styling for the landing page
│   │   ├── helpThing.css     # Styling for the help page
│   │   ├── improveThing.css  # Styling for the improve page
│   │   └── SVlogo.png        # SatyaVichar logo
│   │
│   ├── templates/            # HTML pages
│   │   ├── index.html        # Landing page — hero section, "Why Us", contact info
│   │   ├── index2.html       # Main analysis page — paste news and check
│   │   ├── help.html         # User feedback page — vote if news is Real/Fake
│   │   └── improve.html      # Guide on how to analyze news
│   │
│   └── Extension/            # Chrome browser extension
│       ├── manifest.json     # Extension configuration
│       ├── background.js     # Captures selected text from any webpage
│       ├── popup.html        # Extension popup UI
│       ├── popup.js          # Extension logic — analyzes selected text
│       ├── app.js            # Extension helper script
│       ├── styles.css        # Extension popup styling
│       ├── logo1.png         # Extension logo (large)
│       └── logoOP.png        # Extension icon (small)
│
└── README.md
```

---

## 🧩 Key Components Explained

### `app.py` — The Web Server
- Built with **Flask**.
- On startup, it loads both CSV datasets (`Fake.csv` and `True.csv`) and trains the ML model.
- Serves 4 pages: Landing (`/`), Analysis (`/index2.html`), Help (`/help.html`), and How-to (`/improve.html`).
- API endpoint `/textGen` accepts news text via POST and returns the prediction.

### `dataextract.py` — The ML Brain
- **Loads data**: Combines ~44,000 articles (fake labeled as `0`, real labeled as `1`).
- **Cleans text**: Removes URLs, HTML tags, punctuation, numbers, and special characters using regex.
- **Vectorizes**: Converts cleaned text into numerical features using **TF-IDF Vectorizer**.
- **Trains**: Fits a **Decision Tree Classifier** on 75% of the data.
- **Predicts**: The `manual_testing()` method takes any new text, cleans it, vectorizes it, and returns "Fake News" or "Not Fake".

### `Fake.csv` & `True.csv` — The Training Data
- **Fake.csv** — ~23,000 fake news articles (labeled `class = 0`).
- **True.csv** — ~21,000 real news articles (labeled `class = 1`).
- Each has a `text` column containing the article content.

### Frontend (Web App)
- **Landing Page** (`index.html`) — A professional hero section with "SatyaVichar — The Nation's Truth" tagline, Why Us section, download extension button, contact cards, and social media links.
- **Analysis Page** (`index2.html`) — Chat-like interface where you paste news and click "Check" to get the prediction. Also shows a sample news article for reference.
- **Help Page** (`help.html`) — Shows a news article and asks users to vote "Real" or "Fake" (crowdsourced feedback).
- **Improve Page** (`improve.html`) — Guide on how to critically analyze news yourself.

### Chrome Extension
- A browser extension called **"Satya Vachan"** that lets you right-click selected text on any webpage and check if it's fake news.
- Uses Chrome's `contextMenus` and `storage` APIs.
- Has its own popup UI with an input field and analysis button.

---

## 🚀 How to Run Locally

### Prerequisites
- **Python 3.x**
- **pip** packages: `flask`, `pandas`, `numpy`, `scikit-learn`

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/AKGUPTAA/SatyaVichar.git

# 2. Navigate into the project folder
cd SatyaVichar/SatyaVichar

# 3. Install dependencies
pip install flask pandas numpy scikit-learn

# 4. Run the application
python app.py

# 5. Open your browser and go to:
#    http://127.0.0.1:5000
```

> ⏳ **Note**: The first time you run it, the model takes a few seconds to train on ~44,000 articles. After that, predictions are instant.

### Loading the Chrome Extension
1. Open Chrome → go to `chrome://extensions/`
2. Enable **Developer Mode** (top-right toggle)
3. Click **"Load Unpacked"** → Select the `Extension/` folder
4. The SatyaVichar extension icon will appear in your toolbar

---

## 🛠️ Tech Stack

| Layer            | Technology                                     |
|------------------|-------------------------------------------------|
| Backend          | Python, Flask                                   |
| Machine Learning | scikit-learn (Decision Tree + TF-IDF Vectorizer)|
| Data Processing  | Pandas, NumPy, Regex                            |
| Frontend         | HTML, CSS, JavaScript, Bootstrap 5              |
| Browser Extension| Chrome Extension (Manifest V2)                  |
| Icons/Fonts      | Font Awesome, Google Fonts (Comfortaa, HK Grotesk)|

---

## 📝 Example Usage

**User Input:**
> "Breaking: Government announces new policy to control inflation by freezing all bank accounts nationwide."

**App Response:**
> ❌ **Fake News**

**User Input:**
> "The Reserve Bank of India has maintained the repo rate at 6.5% in its latest monetary policy review."

**App Response:**
> ✅ **Not Fake**

---

## 👥 Team Members

- **Vishnu Tej**
- **Abhijit**
- **Bhargav Krishna Chanamolu**
- **Aditya Gupta**

---

## ⚠️ Disclaimer

This tool is for **educational and awareness purposes only**. No AI model is 100% accurate — always cross-check news from multiple trusted sources before forming an opinion.

---

## 👨‍💻 Author

Made with ❤️ by [AKGUPTAA](https://github.com/AKGUPTAA)
