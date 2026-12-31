# Crop to Cup

An interactive 3D scrollytelling experience tracing a coffee bean's journey from white blossom to dark roast — built as a single, self-contained HTML file with Three.js.

## Live Demo

`https://vilaskr.github.io/coffee-journey-3d/`

## Features

- **Single-file delivery:** No build step, bundler, or external CDN required. Three.js (r160), WOFF2 fonts (`Cormorant Garamond` and `Manrope`), procedural 3D meshes, and preview imagery are all embedded in one HTML file.
- **10-chapter interactive journey:**
  1. Plant — *On the branch*
  2. Blossom — *White blossoms*
  3. Fruit set — *Green cherries*
  4. Ripening — *Ripening*
  5. Harvest — *The pick*
  6. Cutaway — *Inside the cherry*
  7. Drying — *Parchment*
  8. Hulling — *Green coffee*
  9. Roasting — *First crack*
  10. Finish — *The dark roast*
- **Built-in playback & navigation:** Sticky scroll stage, play/pause auto-story mode, previous/next controls, chapter counter (`00 / 10`), progress rail, and subtle pointer parallax tilt.
- **Accessible by default:** Respects `prefers-reduced-motion` and includes fallback imagery.

## Copyright and commercial licensing

The project-specific 3D design and other original materials are reserved to their copyright owner. Viewing the demo is welcome. For commercial use, reuse, or a customised version, contact [Vilas K R](https://github.com/vilaskr). Third-party components remain under their respective licences; see [COPYRIGHT.md](COPYRIGHT.md).

## Usage

Open `index.html` (or `coffee-final-1.html`) directly in any modern web browser, or deploy via **GitHub Pages** (`Settings` → `Pages` → `main` branch / root).

## White-Label Customization (licensed clients)

This configuration is provided for authorised licensees. Please contact the project owner before using or adapting it for a client or business.

Edit the `window.BRAND` object at the top of the HTML file to rebrand the experience:

```js
window.BRAND = {
  pageTitle: "From crop to cup · The coffee journey",
  name: "From crop to cup",
  logo: "", // Optional image URL (defaults to built-in coffee-branch SVG)
  accent: "#e4b681",
  origin: "Coffea · Western Ghats",
  headline: ["The life of", "a bean"],
  intro: "Follow a coffee cherry from the first white blossoms on the branch to the final moments of roasting.",
  button: { text: "Shop our coffee", link: "" } // Shown on the final chapter once a link is set
};
