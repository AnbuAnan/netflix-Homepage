# Netflix Homepage Clone — React

> Pixel-focused recreation of the Netflix home screen in React 18 — featured banner, ranked "Top 10" rows, horizontal title lists, navbar and footer.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![MUI Icons](https://img.shields.io/badge/MUI-icons-007FFF?logo=mui&logoColor=white)

## Components

```
src/Component/
├── Navbar/     # logo, menu, search / profile icons
├── Featured/   # hero banner with title art, Play and More Info actions
├── List/       # List, List1–List3: horizontal rows incl. ranked Top 10 cards
└── Footer/     # social links and footer menu
```

Each component has its own stylesheet; icons come from `@mui/icons-material` and `react-icons`.

Built from the design brief in [Kalvium-Program/netflix-clone-boilerplate](https://github.com/Kalvium-Program/netflix-clone-boilerplate) (see my fork [netflix-clone-React](https://github.com/AnbuAnan/netflix-clone-React)).

## Getting Started

```bash
git clone https://github.com/AnbuAnan/netflix-Homepage.git
cd netflix-Homepage
npm install
npm start          # http://localhost:3000
```

## Deploy to GitHub Pages

`gh-pages` is already configured (`homepage` in `package.json`):

```bash
npm run deploy     # builds and publishes /build to the gh-pages branch
```

## Author

**Anand G** — [GitHub](https://github.com/AnbuAnan)
