# AI Summary Generator Chrome Extension

AI Summary Generator is a **Chrome Extension that summarizes the content of any webpage using Google Gemini AI**.  
It extracts the main text from the current page and generates **brief, detailed, or bullet-point summaries instantly**.

This extension helps users **quickly understand long articles, blogs, and documentation without reading the entire page.**

---

## Features

- 🔹 One-click **AI summary generation**
- 🔹 Multiple summary formats:
  - Brief summary
  - Detailed summary
  - Bullet points
- 🔹 Uses **Google Gemini API**
- 🔹 Automatically extracts article text from webpages
- 🔹 **Copy summary to clipboard**
- 🔹 Simple and clean popup UI
- 🔹 Custom **API key configuration**

---

## Preview 
![Screenshot of extension](Screenshot.png)

![Screenshot of extension](Screenshot2.png)


## How It Works

The extension follows a simple architecture:
```
Popup UI
↓
Content Script extracts webpage text
↓
Popup sends text to Gemini API
↓
AI generates summary
↓
Summary displayed in popup

```

### Workflow

1. Open any webpage.
2. Click the **AI Summary Generator extension icon**.
3. Select the **summary type**.
4. Click **Summarize**.
5. AI generates a summary using Gemini.

---

## Tech Stack

- **JavaScript**
- **HTML**
- **CSS**
- **Chrome Extension APIs**
- **Google Gemini API**
- **Manifest V3**

---

## Project Structure
```
AI-Summary-generator-extension
│
├── manifest.json # Chrome extension configuration
├── popup.html # Extension popup UI
├── popup.js # Main logic for summarization
├── style.css # Styling for popup
├── content.js # Extracts article text from webpage
├── background.js # Handles extension lifecycle events
├── options.html # Page to configure Gemini API key
├── options.js # Logic for storing API key
└── icons/ # Extension icons

```


---

## Installation (Developer Mode)

1. Clone the repository
```
git clone https://github.com/Khushitiwari/AI-Summary-generator-extension.git
```

2. Open **Google Chrome** and go to:
chrome://extensions


3. Enable **Developer Mode**

4. Click **Load Unpacked**

5. Select the extension folder

The extension will now appear in your browser.

---

## Setup Gemini API Key

1. Open the **extension options page**
2. Paste your **Gemini API key**
3. Click **Save**

The API key is stored securely using **Chrome Storage API**.

You can generate a Gemini API key from:

https://makersuite.google.com/app/apikey

---

## Usage

1. Open any webpage.
2. Click the **AI Summary Generator extension icon**.
3. Choose the **summary type** (Brief, Detailed, or Bullet Points).
4. Click **Summarize**.
5. View the AI-generated summary.

You can also **copy the summary to clipboard** using the copy button.

---


## Author

**Khooshi Tiwari**
