# Sandhya Maurya — Shopify Developer Portfolio

A responsive, single-page portfolio website built with HTML, CSS and vanilla JavaScript. It is ready for GitHub Pages.

## 1. Before publishing — personalise these details

Open `index.html` and update:

- `YOUR_EMAIL@example.com` with your professional email address.
- `https://www.linkedin.com/` with your LinkedIn profile URL.
- Add your real professional portrait as `assets/profile-photo.jpg` (see below).
- Review each project description and make sure it reflects your exact contribution and can be shared publicly.
- Add project links and approved screenshots where permitted.

### Add your professional photo

The hero currently uses a designed initials placeholder, not a real photograph. To add your own photo:
1. Copy your professional headshot into the `assets` folder and name it `profile-photo.jpg`.
2. In `index.html`, find the `<div class="portrait-placeholder"...>` element.
3. Replace that entire element with:
   `<div class="portrait-placeholder"><img src="assets/profile-photo.jpg" alt="Sandhya Maurya, Shopify Developer"></div>`
4. Add this CSS to `style.css`:
   `.portrait-placeholder img{width:100%;height:100%;object-fit:cover;object-position:center top;border-radius:inherit}`

## 2. Publish free with GitHub Pages

Your GitHub profile: https://github.com/sandhya1920-git

1. Sign in to GitHub.
2. Create a new **public** repository named `sandhya1920-git.github.io` (this is the GitHub Pages user-site naming format if your account username is exactly `sandhya1920-git`).
3. Upload all files and folders from this project. Make sure `index.html` is in the repository root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then save.
7. Wait for the deployment to finish. Your site should be available at:
   `https://sandhya1920-git.github.io/`

If you prefer to keep this in a repository with another name, GitHub Pages normally publishes it as `https://sandhya1920-git.github.io/repository-name/`.

## 3. Local preview

Double-click `index.html` to preview in a browser, or use VS Code with the Live Server extension.

## 4. Notes

- Hosting and the `github.io` subdomain are free.
- No paid domain is required.
- Google Fonts requires an internet connection; the site otherwise uses local HTML/CSS/JS.
- No frameworks, build tools or paid services are required.
- The project cards use abstract CSS artwork rather than client-owned images. Replace them with approved screenshots if you have permission.
