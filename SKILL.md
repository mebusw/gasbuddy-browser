---
name: gasbuddy-browser
description: Use Playwright (Node.js) to fetch GasBuddy fuel prices for a target city/area (especially Toronto/North York), set fuel type (e.g., Regular 87), and return top station prices. Trigger when users ask to check gas prices on GasBuddy, compare stations, or automate GasBuddy search/sort/filter steps.
---

# GasBuddy Browser Skill

> **⚠️ Important: Use Playwright via `exec` tool, NOT the built-in `browser` tool.**
> The built-in OpenClaw Edge CDP browser cannot reliably wait out Cloudflare's time-based challenge. Direct Playwright via `exec` tool can navigate to the city URL and wait for the challenge to auto-resolve (~10-20 seconds).

## Quick Workflow

1. Navigate directly to the city gas price URL (e.g., `https://www.gasbuddy.com/gasprices/ontario/north-york`)
2. **Wait for Cloudflare challenge to clear** — title will change from "Just a moment..." to "Best Gas Prices & Local Gas Stations in..."
3. Extract station data from the rendered page
4. Return top 5 cheapest stations

## Playwright Script Template

```javascript
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch({
    headless: false,
    args: ['--no-sandbox', '--disable-setuid-sandbox', '--disable-dev-shm-usage', '--disable-gpu']
    // No need for --disable-blink-features=AutomationControlled or custom UA
    // Cloudflare challenge is time-based, not detection-based
  });
  const page = await browser.newPage();

  // Navigate to city page
  await page.goto('https://www.gasbuddy.com/gasprices/ontario/north-york', {
    timeout: 60000,
    waitUntil: 'networkidle'
  });

  // Wait for Cloudflare to clear (title becomes normal)
  let attempts = 0;
  while (attempts < 8) {
    const title = await page.title();
    if (!title.includes('Just a moment') && !title.includes('Cloudflare')) break;
    await page.waitForTimeout(2000);
    attempts++;
  }

  // Optionally scroll to load all stations
  await page.evaluate(() => window.scrollTo(0, document.body.scrollHeight));
  await page.waitForTimeout(1000);

  // Extract station data
  const stations = await page.evaluate(() => {
    const items = document.querySelectorAll('[class*="stationListItem"]');
    return Array.from(items).map(item => {
      const text = item.innerText;
      const lines = text.split('\n').map(l => l.trim()).filter(l => l);
      const brand = lines[0] || '';
      const price = lines.find(l => /^\d{3}$/.test(l)) || '';
      const address = lines.find(l => /^\d+\s+[A-Za-z]/.test(l)) || '';
      return { brand, price, address };
    }).filter(s => s.brand && s.price);
  });

  console.log('Stations found:', stations.length);
  stations.slice(0, 10).forEach((s, i) => {
    const cents = parseInt(s.price);
    const dollarPerLiter = (cents / 100).toFixed(2);
    console.log(`${i+1}. ${s.brand} — $${dollarPerLiter}/L (${s.price}¢) — ${s.address}`);
  });

  await browser.close();
})();
```

## Cloudflare Bypass Strategy

The key insight is **time-based waiting**:

- Cloudflare's managed challenge is **time-based** — it auto-resolves after a few seconds for any IP
- `navigator.webdriver=true` is **not** a blocking factor — Cloudflare passes Playwright browsers regardless
- `--disable-blink-features=AutomationControlled` and custom UA are **not required**
- **Wait for title to change** from `"Just a moment..."` to the actual page title
- Typical total time: **10-20 seconds**
- Do NOT try to click through the challenge — just wait

## Practical Fallbacks

GasBuddy home search is unreliable in automation. Always use direct city URL.

### Common Canada URL patterns

- North York: `https://www.gasbuddy.com/gasprices/ontario/north-york`
- Toronto: `https://www.gasbuddy.com/gasprices/ontario/toronto`
- Markham: `https://www.gasbuddy.com/gasprices/ontario/markham`
- Richmond Hill: `https://www.gasbuddy.com/gasprices/ontario/richmond-hill`
- Scarborough: `https://www.gasbuddy.com/gasprices/ontario/scarborough`
- Vaughan: `https://www.gasbuddy.com/gasprices/ontario/vaughan`

## Data Extraction

Price is in **cents per liter** (3 digits, e.g., `156` = $1.56/L).

CSS class for station cards: `[class*="stationListItem"]`

Lines within each card:
- Line 0: Brand name (e.g., "Esso", "Shell")
- Line 1: Price in cents (3 digits)
- Line 2: Street address
- Subsequent lines: amenities, reviews, etc.

## Filtering and Sorting

- Default is **price ascending** (cheapest first)
- Default fuel type shown: **Regular (87)**
- City pages typically already sorted; verify first 3 prices are non-decreasing
- Open now / payment / brand filters require UI interaction and are hard to automate — state limitation if requested but not available

## Output Template

```
🔥 {City} Gas Prices (Regular 87) — {Date}
========================================
1. Brand — $X.XX/L (XXX¢) — Address
2. Brand — $X.XX/L (XXX¢) — Address
...
```

## Known Pitfalls

- **Don't use the OpenClaw built-in `browser` tool** — it gets blocked every time by Cloudflare (Edge CDP from data-center IP triggers challenge every time)
- **Don't try to click through Cloudflare** — just wait for auto-resolution
- **Cookie banners** are automatically handled by the page; no need to dismiss manually
- **Location search on homepage** is unreliable — always use direct city URL
- **Price units** are cents/liter (CAD), not dollars/gallon
- Expected total wait time: **10-20 seconds** per city page

## Success Criteria

- Page title changes from "Just a moment..." to "Best Gas Prices & Local Gas Stations in..."
- At least 5 station cards extracted with brand, price, and address
- Prices formatted as CAD/L (e.g., $1.56/L)
- Script completes within 60 seconds timeout
