#  SimpleWiki Extractor Project

##  What We’ve Achieved So Far
- Set up a **Python virtual environment (venv)** to keep dependencies clean.  
- Installed and patched **WikiExtractor** (Apertium version) to work with Python 3.13.  
- Downloaded the latest **Simple English Wikipedia dump** from [Wikimedia Dumps](https://dumps.wikimedia.org/simplewiki/).  
- Successfully **extracted raw Wikipedia text** into `wiki.txt`. 🎉  

Now we have a local copy of Wikipedia articles in plain text, ready for further processing.

---

##  How To Reproduce (Step by Step)

1. **Create & activate a virtual environment**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. **Install Apertium WikiExtractor**
   ```bash
   pip install git+https://github.com/apertium/wikiextractor.git
   ```

3. **Download a Wikipedia dump**
   Example:  
   ```bash
   wget https://dumps.wikimedia.org/simplewiki/20250901/simplewiki-20250901-pages-meta-current.xml.bz2 -O simplewiki.xml.bz2
   ```

4. **Run extraction**
   ```bash
   python wikiextractor.py --infn simplewiki.xml.bz2
   ```
   → Outputs `wiki.txt` in the working directory.

---

##  Current Output
- `wiki.txt` — contains all Simple English Wikipedia articles in plain text.  

---

##  Next Steps (TODO)
- [ ] Write a Python parser to **split `wiki.txt` into articles** (title + body).  
- [ ] Store articles in an **SQLite database with FTS5 search** for fast queries.  
- [ ] Build a simple **search interface** (CLI or web app) to query articles.  
- [ ] Integrate a **lightweight LLM** (e.g., DistilBART, T5-small) to paraphrase/summarize search results.  
- [ ] Package everything to run on a **server or Raspberry Pi + SSD**.  

---

 **Goal:** A lightweight, offline, paraphrasing search engine for Wikipedia.  
