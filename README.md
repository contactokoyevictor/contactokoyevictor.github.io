# Victor Okoye — Portfolio

Personal portfolio for employers and recruiters. Static site, free to host on GitHub Pages.

**Live URL (after deploy):** https://contactokoyevictor.github.io/

## Local preview

Open `index.html` in a browser, or from this folder:

```bash
python3 -m http.server 8080
```

Then visit http://localhost:8080

## Free deploy (GitHub Pages)

### Option A — User site (recommended)

Creates https://contactokoyevictor.github.io/

```bash
cd /Users/owner/PycharmProjects/victor-okoye-portfolio
git init -b main
git add .
git commit -m "Add personal portfolio site"
gh repo create contactokoyevictor.github.io --public --source=. --remote=origin --push
```

Then in the repo on GitHub: **Settings → Pages → Deploy from branch → `main` / root**.

### Option B — Project site

```bash
gh repo create victor-okoye-portfolio --public --source=. --remote=origin --push
```

Enable Pages the same way. URL will be:
https://contactokoyevictor.github.io/victor-okoye-portfolio/

## Contents

- Resume PDF: `assets/Victor_Okoye_Resume.pdf`
- Photo: `assets/victor-okoye.jpg`
