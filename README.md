# Srirohith S - Portfolio Website

A one-page, responsive portfolio built with plain HTML, CSS and JavaScript (no frameworks).

## Sections
Hero, At a glance, About, Skills, Projects, Education, Certifications, Contact.
Includes dark mode, mobile menu, scroll-reveal, animated counters, form validation and a back-to-top button.

## Folder structure
```
portfolio/
  index.html
  css/style.css
  js/main.js
  assets/        (images, icons, resume.pdf)
  robots.txt
  sitemap.xml
  README.md
```

## Run locally
Open `index.html` in a browser, or use the VS Code "Live Server" extension.

## Before you publish (checklist)
1. `assets/resume.pdf` is included (made from your resume). Replace it whenever your resume changes. Add your photo and a CampusSelect screenshot (see `assets/PUT-YOUR-FILES-HERE.txt`).
2. Contact form: create a free form at https://formspree.io, then replace `YOUR_FORM_ID` in the `<form action>` in `index.html`.
   Until then, the form opens the visitor's email app instead.
3. Replace the placeholder domain `srirrohith29.github.io/portfolio` in `index.html` (canonical and Open Graph tags), `robots.txt` and `sitemap.xml` if yours is different.
4. Update the Semester 3 CGPA in the "At a glance" and "Education" sections when the result is out.
5. Keep the Reverse Vending Machine card high-level until the patent is filed.

## Publish on GitHub Pages
```
git init
git add .
git commit -m "Add portfolio website"
git branch -M main
git remote add origin https://github.com/SrirRohith29/portfolio.git
git push -u origin main
```
Then on GitHub: Repository > Settings > Pages > Deploy from branch > `main` / root > Save.
Your site will appear at https://srirrohith29.github.io/portfolio/ within a few minutes.

## Publish on Render (Static Site)
New > Static Site > connect the GitHub repo, then use:

| Setting | Value |
|---|---|
| Root Directory | empty if `index.html` is at the top of the repo, otherwise the folder that contains it (for example `portfolio`) |
| Build Command | empty |
| Publish Directory | `.` |
| Environment variables | none |
| Start / Dockerfile | not used for static sites |

Every `git push` redeploys automatically.

### If the page looks unstyled
- Open `https://YOUR-SITE.onrender.com/css/style.css`. If it shows a 404, the Root Directory or Publish Directory is wrong.
- File and folder names are case-sensitive on Render (Linux): `css/style.css`, not `CSS/Style.css`.
- Make sure `index.html` contains `<link rel="stylesheet" href="css/style.css">` in `<head>` and `<script src="js/main.js"></script>` before `</body>`.
- Hard refresh with Ctrl+F5 after each deploy.
