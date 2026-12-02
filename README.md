# MetaPeek

A 100% client-side Social & SEO link preview debugger and meta tag generator. Inspect how any webpage renders across Google Search, WhatsApp, Facebook, X (Twitter), and LinkedIn from a single interface.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-UI-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Client-Side](https://img.shields.io/badge/Architecture-100%25_Client--Side-10B981?style=flat-square)

**Live Application:** [https://heyabir.bro.bd/metapeek/](https://heyabir.bro.bd/metapeek/)

---

## Overview

Checking how a link looks across search engines and messaging apps usually requires jumping between separate debuggers. **MetaPeek** pulls a page's `<title>`, meta description, Open Graph (`og:*`), and Twitter Card (`twitter:*`) tags directly in the browser, renders live previews for five major platforms side by side, and generates clean HTML meta tags ready to copy into your `<head>`.

## Key Features

* **Live URL Metadata Fetching:** Enter any public URL to automatically extract title, description, canonical URL, site name, and preview image.
* **Raw HTML Fallback:** Paste `<head>` markup directly when inspecting local builds or sites that block automated proxies.
* **Real-Time Live Editor:** Edit any field and watch all five platform cards update instantly with live character counters (60 chars for titles, 160 chars for descriptions).
* **Five Platform Previews:**
  * **Google Search** (Desktop SERP)
  * **WhatsApp** (Chat link bubble)
  * **Facebook** (Feed link card)
  * **X / Twitter** (Summary large image card)
  * **LinkedIn** (Post share preview)
* **Quick SEO Audit:** Automatically flags missing tags, character-limit truncation risks, and non-HTTPS URLs.
* **One-Click HTML Generator:** Produces complete Open Graph and Twitter Card tags with a single copy button.
* **Zero Backend:** Runs completely in the browser with no server, database, or tracking.

## Repository Structure

```text
metapeek/
├── index.html      # Complete single-file application (Tailwind CSS + Vanilla JS)
└── README.md       # Project documentation
```
Usage
Open https://heyabir.bro.bd/metapeek/.

Enter a URL and click Fetch Metadata, or click Paste raw HTML instead to parse local <meta> tags.

Adjust any fields in the Live Metadata Editor and review the Quick Audit checks.

Click Copy HTML under Generated Meta Tags and paste the snippet into your site's <head>.