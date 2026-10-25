# 🌸 Blooming Flower

A glowing night-time flower that blooms and sways, built with CSS animations only. A little JavaScript changes the colors.

**Live demo:** https://thevoid0013.github.io/blooming-flower

---

## Tech stack

- **HTML**: one `index.html`, no framework
- **SCSS**: all styling and animation lives in `scss/`, compiled to `css/main.css`
- **JavaScript**: `js/main.js`, only used for changing colors
- **Sass** (`^1.106.1`) as the only dev dependency

## Getting started

```bash
git clone https://github.com/TheVoid0013/blooming-flower.git
cd blooming-flower
npm install
```

Then open `index.html` in a browser. There's no dev server, since it's static files.

### Compiling the styles

```bash
npm run build   # one-off compile: scss/main.scss -> css/main.css
npm run watch   # recompile on every save
```

Edit the SCSS, not `css/main.css`. The CSS file is generated and gets overwritten on the next build.

## Project structure

```
blooming-flower/
├── index.html      # all markup
├── scss/           # source styles (edit these)
├── css/            # compiled output (generated)
├── js/main.js      # color-changing logic
├── favicon.ico
└── package.json
```

## How it works

### Markup
The page is one big stack of `div`s, named in BEM style (`flower__leaf--1`, `flower__light--3`, ...). Everything is drawn with CSS shapes, with no images or SVG.

- `.night`: the dark background
- `.flowers`: wrapper holding three flowers (`flower--1`, `flower--2`, `flower--3`). Each has petals (`flower__leaf`), a white center (`flower__white-circle`), 8 glowing lights (`flower__light`), and a stem with small leaves (`flower__line`)
- `.growing-grass`, `.long-g`, `.flower__g-*`: the grass and foliage around the base

### Intro animation
The `<body>` starts with the class `not-loaded`. TODO: confirm in `main.js` that this class is removed after load so the animations start.

Elements wrapped in `.grow-ans` take a `--d` CSS variable (e.g. `style="--d:2.4s"`) as their animation delay. That staggers the grass and leaves so they grow in one after another, with delays between `1.2s` and `4.8s`.

### Changing colors
TODO: describe what `js/main.js` does, e.g. which CSS variable(s) it sets and when (on page load, on click, ...).

## Customizing

| Want to change | Where |
| --- | --- |
| Colors | TODO: variable name(s) in `scss/` / `js/main.js` |
| Animation speed | `animation-duration` in the SCSS |
| Grow-in timing | the `--d` value on each `.grow-ans` in `index.html` |
| Number of flowers | duplicate a `.flower` block and add matching `flower--N` styles |

## Deploying

The site is plain static files, served from GitHub Pages. Run `npm run build` and commit the updated `css/main.css` before pushing, since Pages won't compile SCSS for you.

## License

ISC (per `package.json`)
