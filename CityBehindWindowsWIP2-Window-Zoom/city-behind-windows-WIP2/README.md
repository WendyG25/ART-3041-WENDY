# The City Behind the Windows — Phase 1

A self-contained interactive miniature exhibition for No. 27 Westbridge Avenue. All environment and character art is derived from Wendy's uploaded images. No additional generated images are included. WebP conversion preserves the image aspect ratios; transparent resident assets retain their alpha channels.

## Run / publish
1. Extract the ZIP. Open `CityBehindWindowsWIP2.html` in a modern browser, or run `python -m http.server 8000` from the extracted folder and visit `http://localhost:8000/CityBehindWindowsWIP2.html`.
2. Upload `CityBehindWindowsWIP2.html` and the entire `city-behind-windows-WIP2/` folder side by side into the root of your existing GitHub Pages repository. Do not replace your portfolio homepage `index.html`. Keep exact capitalization and paths. No backend or API key is needed.
3. GSAP and Google Fonts are optional CDN dependencies. If the network is unavailable, native CSS transitions and system fonts are used. The site remains functional offline. The building uses native vertical page scrolling, a sticky directory, and scroll-based floor highlighting. ScrollTrigger is not required.

## Included
- Cinematic introduction, vertically scrollable facade and open-front dollhouse, rooftop and lobby. The desktop building occupies 75% of the width; exploration starts at street level.
- All 12 individual room images and resident portraits. Floor selection through image regions and a persistent directory; previous/next room navigation.
- Baker's recipe, bread story, mixing demonstration, extra oven glow and dimmable lighting simulation. The mixing demonstration uses a small CSS diagram in a modal, not an alteration of the original room image.
- Five contextual objects in every other room; collectible fictional memories; local storage for explored rooms and collected memories.
- Optional synthesized city-like ambient noise (off by default), fullscreen, keyboard-operable buttons, and reduced-motion controls.
- `apartments.js`: editable floor content, object positions, captions, and memory data. `asset-inventory.json`: source-to-optimized-file mapping. `ASSET-NOTES.md`: limitations.

## Editing
All object hotspot positions are percentages of the original image width/height; edit `x` and `y` in `apartments.js`. Building zones are defined in `script.js` using the original 1024×1536 reference coordinates. Change colors and layout in `style.css`. Story text and the example bread recipe are original fictional draft copy, not text extracted from the images. Replace them with your final writing as needed.

The website uses localized glow overlays and scene fades rather than pretending to animate individual objects embedded in a flattened image. No cutout taxis, curtains, pedestrians or props were supplied, so those remain static. Character cutouts appear beside the rooms and are not inserted into the apartment artwork.

### Resident placement update
All twelve apartment scenes now use independent, percentage-positioned resident layers. Object hotspots remain above the figures. The room caption, duplicate object links and hotspot visibility toggle have been removed; exploration progress remains in the building directory.

## Lobby and object update
Restored lobby interactions from supplied artwork. Recipe book uses three image states; laptop uses closed/open dark-screen states with an optional HTML screen overlay. All are close-up interactions, not replacements of baked-in room objects. Journal keepsakes persist locally.

## Lobby and object update
The lobby uses nine supplied image assets, with 13 elevator destinations (G and 01–12), nine notices, twelve mailbox close-ups and individual letters, a two-step parcel reveal and a fictional unfolded newspaper. Letters, parcel notes and newspaper clippings are saved locally in the journal. Sound is opt-in. The apartment recipe book and laptop interactions are retained. Envelope, parcel and newspaper transitions are simulated with CSS and HTML; the supplied flattened images are not articulated 3D models. The shared open-mailbox image is reused for each resident. The elevator door controls dismiss the panel; no separate door-state artwork is included. The story copy is fictional. Both the root entry page and the folder entry page are included.

## Option C — Antique Storybook typography
Both HTML entry pages load the selected Google Fonts. IM Fell English is the main reading face; La Belle Aurore supplies handwritten notes; Courier Prime supplies metadata; Special Elite supplies typewritten documents; UnifrakturMaguntia supplies the newspaper masthead. Resident letters and saved copies use recipient-specific fonts. Fonts are loaded externally, with system fallbacks. No artwork, positions, audio, animation keyframes or asset paths changed.

## Expanded resident interactions — floors 01–09
Includes 46 new optimized image assets: notebook page states, oven states, palette and brush, designer posters and monitor, accountant financial screen, florist scissors, musician instruments and record player, architectural model views and blueprint, photographer camera, film and album states and five individual prints. The model viewer switches between four supplied views (not a continuous 3D model). Music uses original synthesized notes. Camera shutter reveals a supplied photograph rather than taking a real photo. The financial form edits the fictional rooftop ledger; it is not a full spreadsheet application. Browser storage retains saved notes, ledger values, melody and journal collectibles.
