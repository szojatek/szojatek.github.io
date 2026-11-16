# Szójáték – gyakorló app

Ez a tárhely a gyakorló app forrása. A GitHub Pages innen szolgálja ki az appot: https://szojatek.github.io/

- `docs/` – maga az app, ezt szolgálja ki a GitHub Pages. Ne szerkeszd kézzel, a `build/build.py` állítja elő.
- `build/template.html` – az app sablonja (a Szójáték oldalból kivéve; ha az app változik, ez is frissül).
- `build/static/` – ikonok, manifest, service worker.
- `build/build.py` – a Szójáték adataiból (szavak, haladás, foci-tények) elkészíti a `docs/` mappát. Csak akkor ír, ha változott valami.

A frissítést kézzel kérik: az új szavak a Szójáték oldalról kerülnek ide, a `build/build.py` lefuttatása után. A GitHub Pages pár percen belül közzéteszi ugyanazon a címen.
