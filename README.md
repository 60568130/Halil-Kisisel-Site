# Halil Palta - Personal Website

A one-page personal site adapted from the HTML5 UP "Read Only" theme.

## Publishing with GitHub Pages

1. Create a new repo on GitHub (e.g. `halil-palta.github.io` — if the repo name matches `yourusername.github.io`, the site is published directly at `https://yourusername.github.io`. With any other name, it's published at `https://yourusername.github.io/repo-name`).
2. Upload every file in this folder (index.html, assets/, images/, .nojekyll) to the root of the repo:
   ```bash
   git init
   git add .
   git commit -m "Initial publish"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
3. On GitHub, go to **Settings > Pages** in the repo.
4. Under "Source", choose **Deploy from a branch**, select branch **main** and folder **/(root)**, then save.
5. Within a few minutes your site will be live at `https://YOUR_USERNAME.github.io/YOUR_REPO/`.

## Note on the Contact Form

Since this is a fully static site (GitHub Pages doesn't run a backend/server), the contact form doesn't currently send data anywhere. If you want it to actually send email, sign up for a free service like [Formspree](https://formspree.io) and replace `action="#"` in the `<form method="post" action="#">` line with the URL Formspree gives you. The email and phone links (mailto: / tel:) already work as-is.

## Things You Might Want to Change

- `images/avatar.jpg` — replace with your profile photo
- `images/banner.jpg`, `pic01.jpg`, `pic02.jpg`, `pic03.jpg` — replace with your own images
- The text inside `index.html`
