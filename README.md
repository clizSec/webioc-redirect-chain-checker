# WebIOC: Redirect Chain Checker & IOC Extractor

**A free Chrome extension that shows where a suspicious link really leads.** It records the redirect chain, headers, page source and indicators in your browser, and uploads nothing.

[Install from the Chrome Web Store](https://chromewebstore.google.com/detail/kecdebdfinlfcbobnklcihofifnhbcld) | [Website](https://www.clizsec.com/en/projects/webioc) | [Free browser tools for analysts](https://www.clizsec.com/en/tools)

![WebIOC showing a three step redirect chain](webioc.png)

## What it records

- Redirect chain: HTTP redirects, meta refresh, JavaScript navigation and HSTS upgrades
- Request and response headers, page source and the rendered page
- Indicators: domains, URLs, IPs, emails, scripts and linked files
- MD5, SHA1 and SHA256 of the source and favicons
- Export to JSON, Markdown, HTML or IOC CSV

## How to use it

- Capture This Page records the tab you are on
- Open a URL loads a link and records every step from the first request

## Good to know

- WebIOC opens the real page in your browser. Use an isolated machine or profile for dangerous links, and only investigate what you are allowed to
- It records only when you start a capture
- Captures stay in your browser until you delete them. [Privacy policy](https://www.clizsec.com/en/webioc/privacy)

## Questions and bugs

Open an issue here or write to hello@clizsec.com. Please do not post live malicious links. The source code is not published in this repository.

Made by [Mark Liapustin (clizSec)](https://www.clizsec.com).
