# MST Fuel Issue Logbook — HTML Web App

Pure HTML / CSS / JavaScript version. No Python or server required.

## How to use

### Option 1 — Open locally
1. Unzip the folder
2. Double-click `index.html` (or open it in Chrome / Edge / Safari)

Data is saved in the browser (localStorage) on that device.

### Option 2 — Host online (permanent public link)

**GitHub Pages (free):**
1. Create a GitHub repo
2. Upload `index.html` and `logo.jpg`
3. Settings → Pages → Deploy from branch `main` / root
4. You get: `https://YOUR_USERNAME.github.io/REPO_NAME/`

**Netlify / Cloudflare Pages:**
- Drag-and-drop the folder onto https://app.netlify.com/drop  
  or connect a GitHub repo

## Features
- Fleet and Generator fuel logging
- Manual dip reading + tank level (10,000 L capacity, critical 1,000 L)
- Auto-calculate fuel issued from pump readings
- Excel and CSV download
- Company logo
- Mobile-friendly
- Optional PIN: edit `APP_PIN` in `index.html` (search for `const APP_PIN`)

## PIN (optional)
Open `index.html` in a text editor and change:

```js
const APP_PIN = "";  // change to "1234" to require login
```

## Data
Entries are stored in the browser’s localStorage.  
Export Excel/CSV regularly as a backup.
