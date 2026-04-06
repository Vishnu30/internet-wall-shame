# Internet Wall of Fame & Shame 🚀

A viral, zero-backend website where users submit short messages (flexes, roasts, confessions) and get displayed on a public wall after admin approval.

**No backend. No database. No auth. Just vibes.**

---

## Quick Start

1. Open `index.html` in a browser — it works immediately with demo data
2. Follow the setup steps below to connect your own Google Sheet, Form, and payments

---

## Setup Guide

### Step 1: Create a Google Sheet (Your "Database")

1. Go to [Google Sheets](https://sheets.google.com) and create a new spreadsheet
2. Name it `Wall of Fame Data`
3. Set up these **exact** column headers in Row 1:

   | Name | Message | Link | Tier | Approved | Timestamp |
   |------|---------|------|------|----------|-----------|

4. **Make it public**: File → Share → Publish to web → Entire Document → Publish
5. Also click "Share" (top right) → Change to "Anyone with the link" → Viewer
6. Copy your **Spreadsheet ID** from the URL:
   ```
   https://docs.google.com/spreadsheets/d/THIS_IS_YOUR_ID/edit
   ```

### Step 2: Create a Google Form (Submission Form)

1. Go to [Google Forms](https://forms.google.com) and create a new form
2. Add these fields:
   - **Name** (Short answer, required)
   - **Message** (Short answer, required)
   - **Link** (Short answer, optional)
   - **Tier** (Dropdown: Free / Featured / Premium)
3. Go to **Responses** tab → click the Sheets icon → **Link to existing spreadsheet** → select your Wall of Fame sheet
4. Copy the form's **share link** (Send → Link)

### Step 3: Set Up Razorpay Payment Links

1. Sign up at [Razorpay Dashboard](https://dashboard.razorpay.com)
2. Go to **Payment Links** → Create New
3. Create two links:
   - **Featured Tier**: Amount ₹199, Description "Wall of Fame - Featured"
   - **Premium Tier**: Amount ₹499, Description "Wall of Fame - Premium"
4. For each link, set the redirect URL after payment to:
   - Featured: `https://YOUR_SITE/success.html?name=CUSTOMER_NAME&tier=featured`
   - Premium: `https://YOUR_SITE/success.html?name=CUSTOMER_NAME&tier=premium`
5. Copy both payment link URLs (format: `https://rzp.io/l/xxxxx`)

### Step 4: Configure the Site

Open `index.html` and find the `CONFIG` object near the top of the `<script>` section:

```javascript
const CONFIG = {
  SHEET_ID: 'YOUR_GOOGLE_SHEET_ID',           // From Step 1
  GOOGLE_FORM_URL: 'https://docs.google.com/forms/d/e/YOUR_FORM_ID/viewform',  // From Step 2
  RAZORPAY_FEATURED_LINK: 'https://rzp.io/l/YOUR_FEATURED_LINK',  // From Step 3
  RAZORPAY_PREMIUM_LINK: 'https://rzp.io/l/YOUR_PREMIUM_LINK',    // From Step 3
  SITE_URL: 'https://your-domain.vercel.app',  // Your deployed URL
  TOTAL_PREMIUM_SLOTS: 100,
};
```

Also update the same `CONFIG` values in `success.html`.

### Step 5: Deploy

#### Vercel (Recommended)
1. Push files to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → Import → Select your repo
3. Framework Preset: **Other**
4. Output Directory: `.` (root)
5. Deploy!

#### Netlify
1. Drag and drop the folder at [app.netlify.com/drop](https://app.netlify.com/drop)

#### GitHub Pages
1. Push to a repo → Settings → Pages → Deploy from branch → `main` → root

---

## Admin Workflow

1. User submits via Google Form → entry appears in your Google Sheet
2. Open the sheet and review new entries
3. Set the **Approved** column to `TRUE` for entries you approve
4. The website automatically picks up new approved entries (on page refresh)

---

## How It Works

```
User visits site
    ↓
Clicks "Get Featured"
    ↓
Fills form + picks tier
    ↓
├─ Free → Redirected to Google Form
├─ Featured (₹199) → Razorpay payment → success.html → Google Form
└─ Premium (₹499) → Razorpay payment → success.html → Google Form
    ↓
Admin reviews in Google Sheets
    ↓
Sets Approved = TRUE
    ↓
Entry appears on the wall!
```

---

## File Structure

```
internet-wall/
├── index.html      ← Main site (homepage + modal + everything)
├── success.html    ← Post-payment confirmation page
└── README.md       ← This file
```

---

## Features

- **Dark/Light mode** toggle with localStorage persistence
- **Tier system**: Free / Featured (₹199) / Premium (₹499)
- **Smart sorting**: Premium pinned to top, then Featured, then Free
- **Filter tabs**: All / Premium / Featured / Free
- **Share buttons**: Copy link or share to Twitter/X
- **Live counter**: Shows total entries on the wall
- **Scarcity bar**: "Only X premium slots remaining"
- **Confetti animation** on success page
- **SEO meta tags** for social sharing
- **Mobile-first responsive** design
- **Zero dependencies** — pure HTML/CSS/JS

---

## Customization

- **Colors**: Edit CSS variables in `:root` and `[data-theme="light"]`
- **Fonts**: Change Google Fonts imports and `--font-*` variables
- **Pricing**: Update tier prices in the modal render function
- **Slot limit**: Change `TOTAL_PREMIUM_SLOTS` in CONFIG
- **Demo data**: Edit the `DEMO_DATA` array to change sample entries

---

## License

MIT — Do whatever you want with it.
