<div align="center">
  <img src=".github/icon.svg" width="64" alt="">
  <h1>Extract Color from Image</h1>
  <p>Upload an image and get its main color.</p>
</div>

## Install

```bash
npm install
npm start
```

It opens at `http://localhost:3000`.

## Use

Choose an image. You get its most common color as a hex code, next to the same color at 10% opacity for use as a background. White and see-through pixels are skipped.

If no color covers more than a tenth of the image, nothing is shown. The image never leaves your browser.

## Develop

```bash
npm test
npm run build
```

The color logic is in `src/App.js`.

## License

© [Afnizar Nur Ghifari](https://afnizarnur.com)
