AURELLE - 3D jewellery website
------------------------------
Open index.html in a modern browser (Chrome, Edge, Firefox, Safari). No build step.
Some browsers block textures when opening a file directly. If the jewellery does not show, run a tiny local server:
    python3 -m http.server 8000      then open http://localhost:8000

Files
  index.html        the whole site (HTML, CSS, JS)
  js/three.min.js   Three.js r128 (3D engine)
  images/pieceN.png background-removed, upscaled jewellery used by the site
  images/originals  your original 6 images
Fonts (Cormorant Garamond, Jost) load from Google Fonts when online; a serif/sans fallback is used offline.
To change names or text, edit the PIECES list near the top of the script and the headlines in index.html.
