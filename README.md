# Kaiwen Mo Portfolio

Static portfolio site for software engineering recruiting.

## Live Site

https://kaiwenmo1.github.io/kaiwen_portfolio/

## Focus

The portfolio is organized around recruiter-facing engineering signals:

- Developer infrastructure and CI/security tooling: PatchGuard.
- Data systems and applied ML products: Transfer Rumor Market Impact Engine, World Cup Predictor.
- Systems fundamentals: C++ exchange simulation, MapReduce, scalable search.
- Full-stack and applied ML breadth: social platform, ASL translator, geospatial interface.

## Files

- `index.html` - main professional portfolio.
- `styles.css` - visual system, responsive layout, project cards, motion styles.
- `script.js` - reveal animations, scroll progress, cursor light, and card tilt.
- `my_fun_side.html` - personal page for hobbies, travel, and coursework.
- `search.html` - static search-engine demo snapshot.

## Run Locally

```bash
python3 -m http.server 5500
```

Open:

```text
http://localhost:5500
```

## Update And Publish

```bash
git add index.html styles.css script.js README.md
git commit -m "Polish FAANG-focused portfolio positioning"
git push
```

GitHub Pages updates automatically after the push finishes deploying.
