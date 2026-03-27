# How People Get Rich — Podcast Website

> A professional 5-page podcast website built with semantic HTML5 and external CSS.  
> BIWD2210 Web Technology · Individual Assignment · Limkokwing University Lesotho

---

## Project Structure

```
wealth-podcast/
├── index.html          → Home page (hero, featured episode, recent episodes)
├── episodes.html       → Episode List page (all 181+ episodes)
├── episode-detail.html → Episode Detail page (show notes, timestamps, player)
├── hosts.html          → Host Profiles page (3 full biographies)
├── contact.html        → Contact page (form, social links, FAQ)
├── style.css           → External stylesheet (single CSS file)
├── audio/              → (Add your .mp3 audio files here)
└── README.md           → This file
```

---

## Features Implemented

- ✅ 5 linked pages with consistent navigation
- ✅ Embedded HTML5 audio player on homepage and episode detail
- ✅ Episode lists with titles, dates, descriptions, and tags
- ✅ Full show notes sidebar with timestamps
- ✅ Host biographies with emoji avatars and stats
- ✅ Contact form with Formspree-ready action attribute
- ✅ External CSS stylesheet (no inline styles)
- ✅ Flexbox and CSS Grid layout throughout
- ✅ Fully responsive (mobile, tablet, desktop)
- ✅ Internal hyperlinks between all pages
- ✅ External hyperlinks to Spotify, Apple, Investopedia, Forbes, etc.
- ✅ Ordered and unordered lists used throughout
- ✅ Semantic HTML5 (nav, main, article, section, aside, figure, figcaption, dl, dt, dd)
- ✅ ARIA labels and roles for accessibility
- ✅ Hover effects on cards, buttons, and navigation
- ✅ Animated sound wave indicator on hero card

---

## How to Deploy on GitHub Pages

### Step 1 — Create a GitHub Account
Go to [github.com](https://github.com) and sign up for a free account.

### Step 2 — Create a New Repository
1. Click the **+** button → **New repository**
2. Name it: `how-people-get-rich` (or any name you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload Your Files
**Option A — Upload via browser:**
1. Inside your repository, click **Add file** → **Upload files**
2. Drag and drop all your project files:
   - `index.html`
   - `episodes.html`
   - `episode-detail.html`
   - `hosts.html`
   - `contact.html`
   - `style.css`
3. Click **Commit changes**

**Option B — Use Git (recommended):**
```bash
git init
git add .
git commit -m "Initial commit: How People Get Rich podcast website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/how-people-get-rich.git
git push -u origin main
```

### Step 4 — Enable GitHub Pages
1. In your repository, go to **Settings**
2. Scroll to **Pages** in the left sidebar
3. Under **Source**, select **Deploy from a branch**
4. Set Branch to **main** and folder to **/ (root)**
5. Click **Save**

### Step 5 — Access Your Live Website
Your site will be live at:
```
https://YOUR_USERNAME.github.io/how-people-get-rich/
```
(It may take 1–2 minutes to go live after the first deployment.)

---

## How to Deploy on Netlify (Alternative)

1. Go to [netlify.com](https://netlify.com) and sign up free
2. Click **Add new site** → **Deploy manually**
3. Drag and drop your project folder into the upload area
4. Your site goes live instantly with a URL like:
   ```
   https://your-site-name.netlify.app
   ```

**For automatic deployments from GitHub:**
1. Connect Netlify to your GitHub account
2. Select your repository
3. Leave build settings blank (pure HTML/CSS — no build step needed)
4. Click **Deploy site**

---

## Connecting the Contact Form

The contact form is pre-wired for Formspree:

1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a new form and copy your form ID (looks like `xyzabc12`)
3. In `contact.html`, find this line:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
4. Replace `YOUR_FORM_ID` with your actual form ID
5. Form submissions will be sent to your email automatically

**For Netlify Forms (if using Netlify):**
Add `netlify` attribute to the form tag:
```html
<form action="/contact.html" method="POST" netlify>
```

---

## Adding Audio Files

The audio players reference files in an `audio/` folder. To add real audio:

1. Create an `audio/` folder in your project root
2. Add your MP3 files, e.g.:
   - `audio/ep181-marcus-webb.mp3`
3. The HTML already references these paths — no code changes needed

For testing without audio files, the player will still display correctly, and browsers will show the fallback message.

---

## Assignment Checklist (Marking Rubric)

| Component | Implementation |
|-----------|---------------|
| HTML Structure | Semantic HTML5: `nav`, `main`, `section`, `article`, `aside`, `figure`, `figcaption`, `dl`, `dt`, `dd` |
| CSS Styling | External `style.css` with Playfair Display + DM Sans typography, gold/dark colour scheme |
| Website Layout | CSS Grid and Flexbox used throughout all 5 pages |
| Navigation Menu | Fixed top nav linking all 5 pages, with `.active` state |
| Multiple Pages | 5 pages: index, episodes, episode-detail, hosts, contact |
| Hyperlinks | Internal links between pages + external links to Spotify, Apple, Forbes, Investopedia, etc. |
| Images | Emoji-based artwork with `figcaption` elements (captions included) |
| Video/Audio | `<audio>` element with controls, multiple source formats, fallback text |
| Lists Usage | `<ul>`, `<ol>`, `<dl>` used in episode content, show notes, host bios, FAQ, nav, footer |
| Content Quality | Wealth/entrepreneurship theme, realistic guest stories and financial content |
| Responsiveness | Mobile-first breakpoints at 480px, 768px, 1024px |
| User Experience | Fixed nav, breadcrumbs, hover effects, clear CTAs, logical page structure |
| Creativity | Dark luxury aesthetic, animated sound wave, sticky show notes sidebar |
| Hosting | Ready for GitHub Pages or Netlify (see above) |
| GitHub Repository | Upload all files, write commit messages, include this README |

---

## Technologies Used

- **HTML5** — Semantic markup only
- **CSS3** — Custom properties, Flexbox, Grid, animations, media queries
- **Google Fonts** — Playfair Display (display) + DM Sans (body) + DM Mono (mono)
- **No JavaScript** — Pure HTML and CSS as required

---

*Built for BIWD2210 Web Technology — Limkokwing University of Creative Technology, Lesotho*
