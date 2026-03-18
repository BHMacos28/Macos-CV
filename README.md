# Maciej Makoś — CV & Portfolio

Profesjonalne CV i portfolio webowe. Zbudowane w czystym HTML/CSS/JS bez frameworków.

## 🔗 Live

- **CV:** [index.html](./index.html)
- **Portfolio:** [portfolio.html](./portfolio.html)

## 📁 Struktura projektu

```
/
├── index.html              # Główna strona CV
├── portfolio.html          # Pełne portfolio
├── PRACA.jpg               # Zdjęcie profilowe (praca)
├── WOLNE.jpg               # Zdjęcie profilowe (wolny czas)
└── PROJEKTY/
    ├── PROJEKTY_STUDIA/    # Projekty z okresu studiów
    │   ├── DRACO WORD PRACA NA STUDIA.png
    │   ├── 2 grafiki w 1 zdjęciu plakat alexvein.png
    │   ├── BLACK logo na studia dla firmy fakowej Sonic.png
    │   ├── WHITE logo na studia dla firmy fakowej Soni.png
    │   ├── LOGO logo na studia dla firmy fakowej Soni.png
    │   ├── OKŁADKA MODOWA PROJEKT NA STUDIA mokap.png
    │   ├── OKŁADKA MODOWA PROJEKT NA STUDIA.png
    │   ├── Projekt na studia moja dziewczyna okładka VOUGE MOCKUP.png
    │   └── Vouge Moja dziewczyna.png
    ├── PROJEKTY_BIZNESOWE/ # Realizacje dla klientów
    │   ├── TECHMAGIC.png
    │   ├── Tabakowa Chata.png
    │   ├── QR Kod tabakowa chata.png
    │   ├── QR Vape Room Maków.png
    │   ├── Regulamin tabakowa chata.png
    │   ├── logo BH.png
    │   └── Instagram post - [4-12].png
    └── FILMY/              # Nagrania stron (Git LFS)
        ├── BIZNES HOME.mov
        ├── TABAKOWA CHATA.mov
        └── VAPEROOM STRONA.mov
```

## ⚙️ GitHub Pages

Strona jest gotowa do hostowania na **GitHub Pages**:

1. Wgraj repo na GitHub
2. Idź do `Settings → Pages`
3. Ustaw `Source: Deploy from a branch` → `main` → `/ (root)`
4. Strona będzie dostępna pod `https://[username].github.io/[repo-name]/`

> **Uwaga:** Filmy `.mov` są śledzone przez **Git LFS**. Przed pierwszym pushem zainstaluj Git LFS:
> ```bash
> git lfs install
> git lfs track "*.mov"
> git add .gitattributes
> ```

## 🛠️ Tech Stack

- **HTML5** — semantyczna struktura
- **CSS3** — custom properties, Grid, Flexbox, animations
- **JavaScript** — vanilla JS, IntersectionObserver, requestAnimationFrame
- **Brak frameworków** — zero dependencies

## ✨ Funkcjonalności

- Karuzela wideo z auto-advance i progress barem
- Responsywny design (mobile-first)
- Animacje scroll reveal
- Lightbox dla zdjęć
- Mobilne menu fullscreen
- 3D tilt hover na kartach portfolio
