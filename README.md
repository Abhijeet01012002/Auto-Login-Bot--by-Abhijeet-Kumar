
---

# 🤖 Auto-Login-Bot — Abhijeet Kumar

> 🌀 *“A bot that logs in while you chill like a true shinobi 🥷”*
> Python-based automated login bot for websites & portals. Perfect for practicing **automation, Python scripting, and web interaction**

![Naruto Bot Banner](https://media.giphy.com/media/l0MYt5jPR6QX5pnqM/giphy.gif)

---

## ⚡ Features

* 🌐 Automatically logs into websites or portals
* ⏱️ Customizable delay & interval
* 🔐 Supports multiple accounts via config
* 🧩 Beginner-friendly Python automation project
* ⚡ Easy to modify for different sites

---

## 🧩 Tech Stack

* **Python 3+**
* `selenium` — Browser automation
* `webdriver-manager` — Manage Chrome/Firefox drivers
* `python-dotenv` — Store credentials securely
* `time` & `os` — For scripting

---

## 🚀 Setup Guide

1️⃣ Clone the repo

```bash
git clone https://github.com/Abhijeet07012002/Auto-Login-Bot.git
cd Auto-Login-Bot
```

2️⃣ Create virtual environment and install dependencies

```bash
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # Mac/Linux

pip install -r requirements.txt
```

3️⃣ Create `.env` file with credentials

```
USERNAME=your_username
PASSWORD=your_password
URL=https://example.com/login
```

4️⃣ Run the bot

```bash
python main.py
```

---

## 🧾 requirements.txt

```
selenium
webdriver-manager
python-dotenv
```

---

## 🛡️ .gitignore

```
# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
venv/
env/
.venv/

# dotenv
.env

# VSCode
.vscode/

# macOS
.DS_Store
```

---

## 🔧 Sample `main.py`

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
import os
from dotenv import load_dotenv
import time

load_dotenv()

URL = os.getenv("URL")
USERNAME = os.getenv("USERNAME")
PASSWORD = os.getenv("PASSWORD")

driver = webdriver.Chrome(service=Service(ChromeDriverManager().install()))
driver.get(URL)
time.sleep(2)

# Example login flow (adjust selectors)
driver.find_element(By.NAME, "username").send_keys(USERNAME)
driver.find_element(By.NAME, "password").send_keys(PASSWORD)
driver.find_element(By.XPATH, "//button[@type='submit']").click()

print("Login attempted ✅")
```

---

## 🌀 Naruto Mode Activated

> “A shinobi’s mission is never late… neither is this bot 🥷”

<p align="center">
  <img src="https://media.tenor.com/g0GzvwrL6oYAAAAC/naruto-clouds.gif" width="400" alt="Naruto Bot">
</p>

---

## ✨ Author

**👨‍💻 Abhijeet Kumar**
*Python Developer | Creator of Screen Recorder, Weather Notification & Auto-Login Bots*

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Abhijeet07012002&label=Profile%20Views&color=blueviolet&style=flat-square" alt="Profile views" />
</p>

---
