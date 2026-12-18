# LiveAuction – Live Auction Portal

A responsive frontend-only live auction demo built with HTML5, CSS3 and vanilla JavaScript for task WD-AUC-004.

## Features
- Dashboard with marketplace statistics and featured lots
- Live auction room with simulated countdown, current bid, bid history and quick bid buttons
- Bidder registration and browser-local profile storage
- Auction schedule with status filters
- My bids dashboard
- Live chat simulation
- Admin demo controls to pause/start auctions and extend timers
- Reports with CSV export
- Dark mode and responsive mobile navigation

## Run locally
1. Download and extract the ZIP.
2. Open the extracted `LiveAuction_Portal` folder.
3. Double-click `index.html` to open it in a browser.
4. For best results, open the folder in VS Code and use the Live Server extension.

No database or build tools are required. Demo data is stored in browser `localStorage`; it is not a real multi-user auction backend and no real payments are processed.

## GitHub Pages
Upload `index.html`, `style.css`, `script.js`, and `README.md` directly into the root of a public GitHub repository. In GitHub, open Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save. Wait for deployment, then open the Pages URL.

## Task
Task: WD-AUC-004 – Live Auction Portal  
Company: Data Alcott Systems  
Reference task link: https://www.freeinternships.in/blog/

## Demo notes
The timer, bids, chat, registration, and admin actions are simulated in the browser. Refreshing the same browser retains demo changes through localStorage. Use the Admin panel's Reset demo data button to restore the initial sample state.
