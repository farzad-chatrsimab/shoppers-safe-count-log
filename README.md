# Safe Count Log

A small web app for filling in the store's daily **Safe Count Log**. You type in the day's counts, the app does every calculation, and it prints the finished form on one Letter landscape page.

**Open the app:** https://farzad-chatrsimab.github.io/shoppers-safe-count-log/

Nothing to install. It runs in Chrome or Edge, and you can also install it as an app (see below).

**Counts are never saved.** The day's counts, deposits and sales live only in the open page, and closing or reloading it clears them, so print before you close it. Only the store's **Settings** are remembered (see [Privacy](#privacy)).

## Install it as an app

The Safe Count Log is a Progressive Web App, so it can be installed and works offline once it has been opened.

- **Chrome or Edge on a computer:** open the link and click **Install app** in the top bar (or the install icon at the right of the address bar).
- **iPhone or iPad (Safari):** tap Share → **Add to Home Screen**.
- **Android (Chrome):** tap ⋮ → **Install app**.

It then opens in its own window, with its own icon, like any other program.

## What it does

- **Safe counts.** Choose **TellerMate receipts** (the printout leaves a box in each safe count column to staple the receipt) or **Enter counts** (type coins and bills; each count is checked against the expected safe float).
- **Daily deposit.** Store and Post Office bag numbers, amounts, total and deposit time.
- **Lottery** (Active and In-Active Offline), **Stamps**, **Transit**, **Other** (garbage bags) and **$10 Shoppers Drug Mart coupons.** Enter the counts and the app works out the totals, actual sales and variances.
- **− / + buttons** on every lottery, stamps, other and transit count (hold to keep going, or use the ↑ ↓ keys).
- **Previous totals** are typed in from yesterday's sheet; the app does the rest of the math.
- **Day summary** of every variance, with a green dot for each section that balances.
- **Preview & Print** shows the form exactly as it prints and flags any variance or missing number first.
- **Binder-ready printout.** The top of the page is left blank for the punch holes.
- **Holiday theme.** From **December 1 to January 6** the app gets gentle snow and a seasonal greeting ("Merry Christmas" through Boxing Day, then "Happy New Year"). A string of glass lights sways over the section bar and runs a light show (twinkle, chase, colour sweep, alternate, breathe, sparkle) that changes every few seconds; click a bulb to skip ahead. Santa's sleigh crosses the header about once a minute. The Day summary becomes a snowy night with northern lights and a countdown to Christmas and New Year, and a gold star with a burst of sparkles tops its ring once every section balances. The status dots turn into little ornaments, each section gets a sprig of holly, the notice gets a candy-cane stripe, snow settles on the Preview & Print button, and a snowman stands in a snowy pine forest at the bottom of the page. It turns itself on and off every year, never appears on the printout, stays still for anyone who has reduced motion turned on, and can be switched off in Settings.

## Daily use

1. Open the link. It starts with a blank form dated today (click the date to change it).
2. Fill in the sections. Press **Enter** to jump to the next count. Click a section's header to fold it away; a folded section still shows its total or variance.
3. Type each section's **Previous total** from yesterday's sheet, and enter **Assumed sales** from the sales reports. The app works out **Actual sales** from the counts and shows the variance.
4. Press **Preview & Print**, staple the TellerMate receipts if you use them, and sign. Then close the page; the counts are not kept.

## Settings

Set these up once per computer. They are saved in the browser and used every time the app opens.

- **General:** store number, expected safe float (default $3,000.00), whether the form starts with TellerMate receipts or typed counts, and the holiday theme (On/Off).
- **Items & prices:** the rows in Stamps, Other and Transit. Add, rename, reorder, price or remove them.
- **Lottery:** the ticket price points counted in both lottery sections. Add or remove prices.
- **Floats:** the till floats the form starts with.
- **Your data:** clear the form, reset the settings to the built-in ones, or open the demo.

A change shows up on the form straight away. If you've already started typing counts, the form keeps its current list until you press **Use these items on the form now** (anything already counted is kept).

## Privacy

| | Saved? |
|---|---|
| Store number, safe float, items, prices, lottery price points, floats, holiday theme on/off | **Yes**, in this browser on this computer only |
| Safe counts, deposit, lottery, stamps, transit, other and coupon numbers | **Never**. Cleared when the page is closed or reloaded |
| Anything sent over the internet | **Nothing**. There are no accounts, no servers and no tracking |

- Each computer and browser keeps its own settings. Clearing the browser's site data resets them.
- **Settings → Your data → Reset settings** goes back to the built-in setup.
- Days saved by versions before 2.2 are never read. Version 2.3 picks up only their *settings* once. Clear the site data in the browser to remove the old days completely.

## Try it

Settings → Your data → **Open the demo** loads sample numbers so you can see a filled-in day and its printout. The demo has two sample days for the day-to-day math, and nothing in it is saved.

## Updating

The site is served by GitHub Pages from the `main` branch:

- `index.html` is the app; `manifest.webmanifest` and `sw.js` make it installable and offline-ready; `assets/` holds the logo and icons.
- Push a change and the link updates within a minute or two. The app always checks for a newer `index.html` when it's online.
- If you replace a file in `assets/`, also bump `VERSION` in `sw.js` so installed copies pick it up.

Saved settings are kept through updates.

## Credits

Designed and developed by **Farzad Chatrsimab**.
