# 🧠 Personal Memory Agent

A simple AI assistant built with **Streamlit** that remembers events, shows them with an animated avatar, and reminds you when they're close.

## Features
- Save events with natural language (`Remember: Meeting tomorrow at 3pm`)
- Daily briefing when you open the app
- Reminders for events within 30 minutes
- Avatar with idle blinking animation
- Optional text-to-speech

## Run locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Deploy on Streamlit Cloud
1. Push this folder to a GitHub repo.
2. Go to [streamlit.io/cloud](https://streamlit.io/cloud) and connect your repo.
3. Set the main file to `app.py`.
4. Deploy and get your live link!
