# Laxmikant Konke: Developer Portfolio

A responsive single-page portfolio built with plain HTML, CSS and JavaScript. There is no build step and no dependencies, so it deploys anywhere that serves static files.

## File structure

```
portfolio/
├── index.html      # all content and structure
├── style.css       # theme (light/dark), layout, responsive rules
├── script.js       # theme toggle, mobile menu, scroll effects, contact form
├── assets/
│   └── Laxmikant_Konke_Resume.pdf   # used by the "Download Resume" button
└── README.md
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Things to fill in before publishing

1. **Project links.** In `index.html`, search for `TODO` and `data-placeholder`. Replace each `href="#"` with the real GitHub repo or live demo URL. Until you do, clicking those buttons shows a "Link not added yet" message.
2. **Your photo.** In the hero section, replace the `LK` placeholder `<div class="photo">` with the `<img>` tag shown in the comment, and put your image at `assets/photo.jpg`.
3. **Resume.** Replace `assets/Laxmikant_Konke_Resume.pdf` with your latest PDF (keep the same file name).
4. **Site URL.** After deploying, add a `<link rel="canonical" href="https://your-site-url/">` tag in `<head>` if you like.

## Contact form

By default the form opens the visitor's email app with the message pre-filled, so no server is needed. To receive messages straight to your inbox instead:

1. Create a free form at [formspree.io](https://formspree.io) and copy your form ID.
2. In `index.html`, change `<form class="form" id="contactForm" novalidate>` to
   `<form class="form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">`.
3. Delete the "Contact form" block at the bottom of `script.js`.

## Deploy

### GitHub Pages
1. Create a new repository (for example `portfolio`) and push these files to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://laxmikantkonke.github.io/portfolio/` after a minute or two. Name the repo `laxmikantkonke.github.io` to get the shorter `https://laxmikantkonke.github.io/`.

### Vercel
1. Push the files to a GitHub repository.
2. On [vercel.com](https://vercel.com), choose **Add New → Project** and import the repository.
3. Leave the framework preset as **Other**, with no build command and no output directory, and click **Deploy**.

### Netlify (alternative)
Drag and drop the `portfolio` folder onto [app.netlify.com/drop](https://app.netlify.com/drop).

## Customising

- **Accent color:** change `--accent` (and the dark-mode value) at the top of `style.css`.
- **Content:** every section lives in `index.html`; edit the text directly.
