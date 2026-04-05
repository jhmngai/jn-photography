# Photography Portfolio

A minimalist photography portfolio powered by a single `photos.json` config file. Deploy on Vercel for automatic updates whenever you push to GitHub.

---

## Quick Start

### 1. Set up GitHub repo
```bash
cd portfolio
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/photography-portfolio.git
git push -u origin main
```

### 2. Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Select your `photography-portfolio` repo
4. Click **Deploy** — no build settings needed, it's plain HTML
5. Your site is live at `your-project.vercel.app`

### 3. (Optional) Custom domain
In Vercel dashboard → Settings → Domains → add your custom domain.

---

## Adding a New Photo

**Step 1:** Drop your image file into the right folder:
```
images/sports/my-new-photo.jpg
images/landscape/my-new-photo.jpg
images/urban/my-new-photo.jpg
```

**Step 2:** Open `photos.json` and add one line to the right section:
```json
{ "src": "images/sports/my-new-photo.jpg", "title": "Photo Title", "detail": "Event or Location" }
```

**Step 3:** Push to GitHub:
```bash
git add .
git commit -m "added new sports photo"
git push
```

Vercel auto-deploys in ~30 seconds. That's it!

---

## Project Structure

```
portfolio/
├── index.html          ← The website (don't need to edit this)
├── photos.json         ← THE ONLY FILE YOU EDIT to manage photos
├── README.md           ← This file
└── images/
    ├── sports/         ← Drop sports photos here
    ├── landscape/      ← Drop landscape photos here
    ├── urban/          ← Drop urban photos here
    └── about/          ← Your portrait / about photo
```

---

## photos.json Reference

### Site settings
```json
"site": {
  "name": "Your Name",
  "tagline": "Photography",
  "email": "hello@yourname.com",
  "social": {
    "instagram": "https://instagram.com/yourname",
    "vimeo": "https://vimeo.com/yourname"
  }
}
```

### Hero slideshow
```json
"hero": [
  {
    "image": "images/sports/hero-shot.jpg",
    "tag": "Sports Action",
    "title": "Your Headline<br>Goes Here"
  }
]
```

### Photo sections
```json
"sections": [
  {
    "id": "sports",          ← used for nav links and grid layout
    "number": "01",          ← displayed next to section title
    "title": "Sports Action",
    "photos": [
      { "src": "images/sports/photo.jpg", "title": "Title", "detail": "Location" }
    ]
  }
]
```

### Adding a new category
Add a new object to the `sections` array. The `id` value controls the grid layout — by default it uses a standard grid. To get the custom layouts, use `"id": "sports"`, `"id": "landscape"`, or `"id": "urban"`.

---

## Image Tips

- **Recommended size:** 1600–2400px on the longest edge
- **Format:** JPG at 80–85% quality (best size/quality balance)
- **Hero images:** at least 1920px wide
- **File names:** use lowercase with hyphens: `golden-hour-palouse.jpg`
- **Keep total repo under 1GB** for fast Vercel deploys (optimize images with [Squoosh](https://squoosh.app))
