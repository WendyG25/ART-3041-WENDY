# The City Behind the Windows — Phase 1

A self-contained interactive miniature exhibition for No. 27 Westbridge Avenue. All environment and character art is derived from Wendy's uploaded images. No additional generated images are included. WebP conversion preserves the image aspect ratios; transparent resident assets retain their alpha channels.

## Run / publish
1. Extract the ZIP. Open `index.html` in a modern browser, or run `python -m http.server 8000` from the extracted folder and visit `http://localhost:8000`.
2. Upload the contents of the project folder (including `assets`) into the repository or a dedicated subfolder. In GitHub Settings > Pages, publish from your chosen branch and folder. Keep all paths relative. No backend or API key is needed.
3. GSAP and Google Fonts are optional CDN dependencies. If the network is unavailable, native CSS transitions and system fonts are used. The site remains functional offline. ScrollTrigger is not used because the experience uses scene navigation rather than scroll-driven sections.

## Included
- Cinematic introduction, facade and open-front dollhouse, rooftop and lobby.
- All 12 individual room images and resident portraits. Floor selection through image regions and a persistent directory; previous/next room navigation.
- Baker's recipe, bread story, mixing demonstration, extra oven glow and dimmable lighting simulation. The mixing demonstration uses a small CSS diagram in a modal, not an alteration of the original room image.
- Five contextual objects in every other room; collectible fictional memories; local storage for explored rooms and collected memories.
- Optional synthesized city-like ambient noise (off by default), fullscreen, keyboard-operable buttons, reduced-motion and hotspot visibility controls.
- `apartments.js`: editable floor content, object positions, captions, and memory data. `asset-inventory.json`: source-to-optimized-file mapping. `ASSET-NOTES.md`: limitations.

## Editing
All object hotspot positions are percentages of the original image width/height; edit `x` and `y` in `apartments.js`. Building zones are defined in `script.js` using the original 1024×1536 reference coordinates. Change colors and layout in `style.css`. Story text and the example bread recipe are original fictional draft copy, not text extracted from the images. Replace them with your final writing as needed.

The website uses localized glow overlays and scene fades rather than pretending to animate individual objects embedded in a flattened image. No cutout taxis, curtains, pedestrians or props were supplied, so those remain static. Character cutouts appear beside the rooms and are not inserted into the apartment artwork.
