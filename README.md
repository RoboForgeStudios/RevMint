# RevMint Static Website (GitHub Pages)

This folder is excluded from the main app repository via `.gitignore` (`/website`), so you can publish it directly to a **public GitHub repository** and enable **GitHub Pages**.

## Quick Deploy to GitHub Pages

```bash
cd website
git init
git add .
git commit -m "Initial RevMint landing, privacy policy, and terms"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/revmint-site.git
git push -u origin main
```

Then in GitHub → **Repository Settings → Pages**:
- Source: **Deploy from a branch**
- Branch: `main` / `/ (root)`

Your live URLs for Google Play Console will be:
- Website: `https://<YOUR_USERNAME>.github.io/revmint-site/`
- Privacy Policy: `https://<YOUR_USERNAME>.github.io/revmint-site/privacy.html`
- Terms of Use: `https://<YOUR_USERNAME>.github.io/revmint-site/terms.html`

> **Before publishing:** Check `support@roboforgestudios.com` in `index.html`, `privacy.html`, and `terms.html` and replace it with your active Google Play Console developer email if different.
