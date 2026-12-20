# Mini Google 1998

A small, retro-inspired search engine demo built for a first-year AI Lab project. It recreates the look of an early search page and compares two ways of ranking search results:

- **Keyword Count** — ranks pages by how often the search term appears in their text.
- **PageRank (Random Surfer)** — ranks pages using the link structure between pages, rather than keyword frequency alone.

The goal is to demonstrate why counting keywords is easy to manipulate and how link-based ranking can provide a different view of page importance.

## Features

- A simple interface inspired by the visual style of Google in 1998.
- Search across a small, built-in dataset of nine sample web pages.
- Side-by-side comparison of keyword-count ranking and PageRank ranking.
- Case-insensitive, whole-word keyword matching.
- Highlighting of matching terms in result snippets.
- Quick-search examples: `pizza`, `food`, `pune`, and `chai`.
- An educational takeaway explaining the ranking comparison.

## How It Works

### 1. Keyword Count

For each page, the app counts how many times the search term appears in the page text. Pages with more matches are shown first.

This is straightforward, but a page can rank highly simply by repeating a keyword many times.

### 2. PageRank with a Random Surfer

The demo estimates PageRank by simulating **100,000 random-surfer moves** across the sample pages:

- The surfer follows a randomly selected outgoing link with an **85% probability**.
- The surfer jumps to a random page with a **15% probability**.
- Page visits are counted, and each page's share of total visits is displayed as its estimated PageRank score.

The PageRank results are sorted by this score. Since the simulation uses JavaScript's random number generator, the exact scores and ordering can vary between page loads.

## Tech Stack

- HTML
- CSS
- Vanilla JavaScript

There are no frameworks, package installations, build tools, or external libraries required.

## Run Locally

1. Clone this repository:

   ```bash
   git clone https://github.com/chanchalagarwal3580/MINI-GOOGLE-1998.git
   ```

2. Open the project folder:

   ```bash
   cd MINI-GOOGLE-1998
   ```

3. Open `index.html` in a web browser.

You can also double-click `index.html` from your file manager. The project runs locally in the browser.

## Try It

Start with the sample query **pizza** to see how keyword repetition can affect the left-hand ranking and how the link structure affects the PageRank ranking on the right.

Other sample searches include:

- `food`
- `pune`
- `chai`

## Project Scope and Limitations

This is an educational demonstration, not a production search engine.

- The dataset contains nine hard-coded sample pages; it does not crawl or index the live web.
- PageRank is estimated with a random-surfer simulation, so results can vary slightly between runs.
- The ranking algorithms operate on the sample page text and links defined in the source code.
- The displayed URLs are illustrative; the app does not fetch those websites.

## Repository Structure

```text
MINI-GOOGLE-1998/
└── index.html
```

## Learning Outcomes

This project demonstrates:

- Basic information retrieval using keyword matching.
- The role of hyperlinks in link-based ranking.
- The random-surfer intuition behind PageRank.
- How different ranking strategies can produce different search results.

---

**Project:** Mini Google 1998  
**Context:** First-Year AI Lab  
**Repository:** https://github.com/chanchalagarwal3580/MINI-GOOGLE-1998
