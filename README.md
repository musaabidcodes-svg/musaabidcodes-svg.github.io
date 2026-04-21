# Musa Bin Abid — Portfolio

Clean, minimal, dark-themed portfolio for an AI Automation Engineer.

## File Structure

```
portfolio/
├── index.html     — All HTML content and structure
├── styles.css     — Complete CSS (custom properties, responsive)
├── script.js      — Nav scroll, mobile menu, scroll reveal
└── assets/        — Add your screenshots here (create this folder)
```

## Before You Publish — Checklist

### Replace placeholders in index.html:
- `[yourusername]` in the GitHub links (appears twice)
- `#` in project Demo and GitHub buttons — add your real URLs
- Screenshots: add images to an `assets/` folder and update the `project__visual` sections

### Customization tips:
- **Accent color**: Edit `--accent: #CCFF00` in styles.css to change the signature color
- **Stats**: Update the numbers in the About section to match your real work
- **Projects**: Add or remove projects by copying/removing `<article class="project">` blocks

## Deploy to Netlify (fastest)

1. Drag and drop the `portfolio/` folder onto [app.netlify.com/drop](https://app.netlify.com/drop)
2. Your site is live immediately at a Netlify URL
3. Connect a custom domain from Netlify settings if needed

## Deploy to Vercel

1. Push the `portfolio/` folder to a GitHub repository
2. Go to [vercel.com](https://vercel.com), import the repository
3. Vercel auto-detects static HTML — click Deploy

## Adding Screenshots

Create an `assets/` folder inside `portfolio/` and add your screenshots there. Then in `index.html`, replace each placeholder block like this:

```html
<!-- BEFORE (placeholder) -->
<div class="project__placeholder">
  <span>Add Screenshot or Demo</span>
</div>

<!-- AFTER (real screenshot) -->
<img src="assets/whatsapp-bot.png" alt="WhatsApp AI Booking Assistant" />
```

## Recommended screenshot sizes
- Width: 800–1200px
- Aspect ratio: roughly 16:9 or 4:3
- Format: .webp preferred, .png or .jpg acceptable
