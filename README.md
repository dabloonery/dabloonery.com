# dabloonery.com

The dabloonery website. Plain HTML, CSS and a little JavaScript, served by GitHub Pages. No build step.

- `index.html`: every section; `site.js` shows one at a time from the address (`#tirekick`, `#rules`...).
- `tokens.css`, `components.css`: copied from the dabloonery kit. `site.css`: this site's layout.
- `fonts/`: Archivo and IBM Plex Mono (SIL Open Font License, `fonts/OFL.txt`), a 5 KB cut of Bricolage Grotesque for the Tirekick wordmark (`fonts/BRICOLAGE-LICENSE.md`), and 1 KB cuts of Zilla Slab and Fraunces for the Easement and Sieve wordmarks (`fonts/OFL.txt`). All served from here.
- `img/`: Tirekick's icon and a screenshot from its store listing, Easement's icon and first store screenshot, and Sieve's icon and first store screenshot. Tirekick's icon is adapted from the "tire" icon in Phosphor Icons, and Sieve's icon is adapted from Phosphor Icons too (MIT License, `img/LICENSE-phosphor.txt`). Easement's icon is a slab serif E redrawn by hand from Zilla Slab Bold's proportions (SIL Open Font License, `fonts/OFL.txt`).
- `easement/privacy/`: Easement's privacy policy (linked from its Chrome Web Store listing). `easement/` forwards to the Easement tab.
- `sieve-privacy/`: Sieve's privacy policy (linked from its Chrome Web Store and Edge listings). `sieve/` forwards to the Sieve tab and `sieve/privacy/` to the policy.

To preview, open `index.html` in a browser, or run `python3 -m http.server` in this folder.
