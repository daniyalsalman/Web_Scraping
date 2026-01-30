# Remote Job Scraper & Emailer

A Python tool that scrapes the **RemoteOK API** for the latest job postings, saves them into an Excel spreadsheet, and emails the file to a target recipient.

## Features
* Scrapes real-time data from RemoteOK.
* Generates an `.xls` report automatically.
* Sends automated emails via Gmail SMTP (SSL).

## Setup
1. Clone the repo: `git clone (repo url of this repo here)`
2. Install dependencies: `pip install -r requirements.txt`
3. Create a `.env` file with your `EMAIL_USER` and `EMAIL_PASS`.
4. Run the script: `python remoteok_scraper.py`