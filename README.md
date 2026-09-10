# Jayden Cavanagh — Portfolio

A static portfolio for music, moving image, installation, and visual studies by Jayden Cavanagh. The site is published through GitHub Pages from the `docs/` directory.

## Site structure

- `docs/index.html` — curated homepage and selected-work index
- `docs/projects/extangled/` — complete Extangled installation documentation
- `docs/projects/visualizers/` — audiovisual previews and YouTube collection
- `docs/projects/wavesilk/` — Wavesilk image series
- `docs/projects/studies/` — Environments, Harmonograph Studies, and Abst Ring
- `docs/style.css` — shared responsive design system
- `docs/script.js` — deferred media loading, viewport playback, reveal behavior, header state, and chemistry field
- `docs/media/` — image and video assets

## Previewing locally

Opening the HTML files directly does not reproduce GitHub Pages behavior for every media source. Run a local web server from the repository instead:

```bash
cd docs
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in a browser. Stop the server with `Control + C`.

## Publishing

GitHub Pages serves the `docs/` directory from the `main` branch. After reviewing the local preview:

```bash
git add docs README.md
git commit -m "Build editorial portfolio project pages"
git push origin main
```

Allow GitHub Pages a few minutes to update, then hard-refresh the live site.

## Design and performance decisions

- Off-white paper tone, restrained serif typography, hairline divisions, and a mostly monochrome presentation
- A subtle generative chemistry field that becomes static on touch devices
- Editorial project rows on desktop and natural single-column pacing on mobile
- Natural image proportions for project documentation, including vertical Extangled material
- Full-quality featured images and video posters
- Responsive gallery images for lower mobile transfer cost
- SoundCloud and large local videos loaded only after visitor interaction
- Viewport-aware video pausing and a reduced canvas rendering rate
- Reduced-motion, keyboard-focus, touch, and semantic-navigation support

## Revision record

### Performance pass

- Added responsive WebP variants
- Deferred SoundCloud and large video transfers
- Reduced chemistry-field rendering work
- Removed expensive fixed-header backdrop blur

### Editorial pass

- Rebuilt the homepage as a selected-work index
- Added dedicated Extangled, Audio Visualizers, Wavesilk, and Studies pages
- Reorganized long galleries into project-specific narratives
- Restored full-quality poster imagery for local animation previews
- Corrected deferred SoundCloud activation and refined the Abst Ring preview
- Added shared project navigation and consistent responsive layouts

### Weavesilk, Extangled, and readability pass

- Corrected Wavesilk as browser-based solo drawings made while listening to music
- Added six Wavesilk works with responsive image variants
- Expanded Extangled with five installation, audience, material, and TouchDesigner images
- Added the four contributors and UCSB MAT advisers to the Extangled project record
- Replaced the Extangled opening image with a clearer full-installation view
- Cropped captured interface controls from an exhibition photograph
- Increased small captions, labels, and project metadata for readability

Development-assistance information is recorded in `cavanagh_ai.txt`.
