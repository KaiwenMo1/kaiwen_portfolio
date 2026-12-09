# Kaiwen Mo Portfolio

[Live portfolio](https://kaiwenmo1.github.io/kaiwen_portfolio/)

Static GitHub Pages site for software engineering recruiting. The home page introduces my experience and three selected projects: CurbOS, PatchGuard, and the C++ Exchange Simulator. Additional projects and research are in the expandable archive.

## Run locally

```bash
python3 -m http.server 5500
```

Open `http://localhost:5500/`. No build, secrets, or project submodules are required.

## Maintain and publish

- `index.html` and `portfolio.css`: home page and professional layout.
- `resume.html` and `Kaiwen_Resume_SWE.pdf`: public résumé. When editing the HTML, update the PDF using the browser's **Print → Save as PDF** with Letter paper and browser headers and footers disabled.
- `my_fun_side.html`, `search.html`, and `styles.css`: personal page and static search screenshot.
- `images/curbos-parking-map.png`: screenshot from the [public CurbOS repository](https://github.com/KaiwenMo1/CurbOS/tree/main/docs/context/media).

Commit the changed site files and push to `main`. The linked demo apps are deployed separately and their source code is not part of this site.
