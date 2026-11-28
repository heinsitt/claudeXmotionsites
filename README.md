# Hein Sitt Tun — Portfolio

Static site. Open `index.html` or deploy the folder to GitHub Pages / Vercel as-is.

```
portfolio/
├── index.html
└── assets/
    ├── images/
    │   └── profile.jpg        <- your About photo (replace this file to change it)
    ├── certs/                 <- certificate / badge images (PNG)
    │   ├── aws-cloud-quest-cloud-practitioner-training-badge.png
    │   ├── lfs162-introduction-to-devops-and-site-reliability.png
    │   ├── 100daysofdevops.png
    │   ├── 100daysofaws.png
    │   ├── 100daysofazure.png
    │   └── ef-set.png
    ├── icons/                 <- tech stack icons (SVG, brand colours)
    └── video/
        └── hero.mp4           <- optional: your self-hosted background video
```

Add a certificate image: put it in `assets/certs/`, then copy an existing `<a class="cert">` card in `index.html`.
