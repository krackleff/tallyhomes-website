# TallyHomes Website

A clean, professional single-page outreach website for TallyHomes — a private real estate investment firm focused on buy-and-hold multifamily properties.

## Purpose

This site is designed to be shared directly with potential capital partners. It is intentionally concise, professional, and focused on communicating:

- Investment philosophy (Buy & Hold + Multifamily specialization)
- Transition from solo operator to partnership opportunities
- Clear next step (contact)

## Project Structure

```
tallyhomes-website/
├── index.html       # Complete site (Tailwind via CDN)
├── assets/
│   └── logo.png     # Your official logo
└── README.md
```

No build step required. Pure static HTML + CSS + JS.

## Local Preview

1. Open the folder in your terminal
2. Run any local static server, e.g.:

```powershell
cd tallyhomes-website

# Option A: Python
python -m http.server 8080

# Option B: Node (if installed)
npx serve .
```

3. Open http://localhost:8080

Or simply double-click `index.html` (most features work).

## Deploy to Cloudflare Pages

### Recommended: Git + Cloudflare

1. Create a new GitHub repository (public or private).
2. Push this folder (or the entire repo) to GitHub:
   ```bash
   git init
   git add .
   git commit -m "Initial TallyHomes site"
   git remote add origin https://github.com/YOUR-USER/tallyhomes-site.git
   git push -u origin main
   ```
3. Go to [dash.cloudflare.com](https://dash.cloudflare.com) → Pages → Create a project.
4. Connect your GitHub repo.
5. Settings:
   - **Build command**: (leave empty)
   - **Build output directory**: (leave as `/` or `.`)
   - **Root directory**: (optional) leave blank if repo root is the site
6. Deploy.

Your site will be live at `your-project.pages.dev`.

### Quick Deploy (no Git)

1. Zip the entire `tallyhomes-website` folder.
2. In Cloudflare Pages → Create project → Direct Upload.
3. Upload the zip (or drag the folder).
4. Deploy.

### Custom Domain (optional)

After deployment:
- Go to your Pages project → Custom domains
- Add your domain and follow the DNS instructions.

## Customization

### Update Contact Email
Edit `partner@tally.homes` in `index.html`.

### Add More Details
- Portfolio summary
- Specific markets
- Deal criteria
- Principal bio

All changes are made directly in `index.html`.

### Add a Real Contact Form
Current contact is a direct email link (reliable and zero dependencies).

For a form later, easy options:
- [Formspree](https://formspree.io) — free tier
- [Tally.so](https://tally.so)
- Cloudflare Workers + email (advanced)

### Logo
Logo is referenced from `/assets/logo.png`. 
Replace the file to update branding (keep same filename and dimensions).

## Design Notes

- Built with Tailwind CSS (via CDN) for simplicity and speed.
- Navy color palette (#0F2942) matches your logo.
- Fully responsive (mobile + desktop).
- Fast and lightweight — ideal for Cloudflare edge.
- Accessible keyboard navigation and clean typography.

## Need Updates?

Common future additions:
- Portfolio page or case studies section
- Investment criteria PDF download
- Markets map or list
- Testimonials / references (when appropriate)

Let me know if you'd like any of these added.

---

Built for TallyHomes. Ready to deploy to Cloudflare Pages.