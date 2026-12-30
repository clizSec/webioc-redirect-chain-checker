# WebIOC: Redirect Chain Checker & IOC Extractor

![WebIOC: Where does that link really go? Record the redirects and clues, right in Chrome.](banner.png)

**A free Chrome extension that shows where a suspicious link really leads.** It records the redirect chain, headers, page source and indicators in your browser, and uploads nothing.

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/kecdebdfinlfcbobnklcihofifnhbcld) | [Website](https://www.clizsec.com/en/projects/webioc) | [Free browser tools for analysts](https://www.clizsec.com/en/tools)

![WebIOC showing a three step redirect chain](webioc.png)

## Why

A suspicious link often passes through several addresses before it shows the real page. WebIOC records every step it sees and collects the evidence in one place, so you can check it, export it or add it to a ticket.

## What it does

- Redirect chain: HTTP redirects, meta refresh, JavaScript navigation and HSTS upgrades
- Request and response headers, page source and the rendered page
- Indicators: domains, URLs, IPs, emails, scripts and linked files
- MD5, SHA1 and SHA256 of the source and favicons
- Export to JSON, Markdown, HTML or IOC CSV

## How to use it

1. Install WebIOC, then click its icon to open it
2. Press Capture This Page for the tab you are on, or use Open a URL to record a link from its first request
3. Check the redirects and indicators, then export what you need

WebIOC opens the real page in your browser. Use an isolated machine or profile for dangerous links, and only investigate what you are allowed to.

## Requirements

- Google Chrome
- Access to the sites you open, so it can read the headers, redirects and source of the pages you capture

## Privacy

- Runs in your browser. No account, no API keys and no analytics
- It records only when you start a capture, not your everyday browsing
- Captures stay in your browser until you delete them. They are never sent to the developer
- A capture contacts the site you investigate. Lookup buttons such as VirusTotal open that site with the value you clicked
- Read the full [privacy policy](https://www.clizsec.com/en/webioc/privacy)

## Questions and bugs

Open an issue here or write to hello@clizsec.com. Please do not post live malicious links. The source code is not published in this repository.

Made by [Mark Liapustin (clizSec)](https://www.clizsec.com).
