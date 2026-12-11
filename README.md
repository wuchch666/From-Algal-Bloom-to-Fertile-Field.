# ALGAE TO VALUE — Project Website

A static, responsive three-page research website built from the supplied `Product website.pdf`.

## Pages

- `index.html` — Project Description
- `results.html` — Experimental Results
- `hardware.html` — Hardware

## Run locally

1. Unzip the folder.
2. Open `index.html` in a browser.

No build tools, package installation or server-side code are required.

## Publish publicly

### GitHub Pages (free static hosting)

1. Create a new public repository on GitHub.
2. Upload **all files and the `assets` folder** from this website folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under the build/deployment source, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The public URL will appear in the Pages settings.

### Netlify (drag-and-drop)

1. Sign in to Netlify.
2. Choose **Add new site → Deploy manually** (wording may vary).
3. Drag the unzipped `algae-to-value-website` folder into the deployment area.
4. Netlify will provide a public URL.

## Editing

- Edit page content in `index.html`, `results.html` or `hardware.html`.
- Edit colours, typography and layout in `styles.css`.
- Edit mobile navigation and scroll reveal behaviour in `script.js`.
- Replace images in `assets/` if you have updated originals. Keep the filenames unchanged or update the corresponding HTML `src` paths.

## Source and accuracy notes

- Figures in `assets/` were extracted from the supplied project PDF.
- The experimental values on the Results page follow the report, including the distinction between kelp degradation rate and AOS yield.
- The report describes the 14-day dual-strain fermentation result as 60.50 ± 12.57% kelp degradation.
- The Hardware page summarizes the proposed design and does not present it as a commercially validated machine.
- Before public release, confirm the temperature/time descriptions in the hardware workflow, which differ from the separate experimental fermentation description in the PDF.
- Review biosafety wording and any institutional/publication requirements before making the site public. The website intentionally does not claim that the SRRz design proves complete elimination of viable engineered cells.
- Add your team name, project year, contact details and any required acknowledgements before publication.
- Confirm that all photos, diagrams and external references may be published publicly.

## Technical details

- Plain HTML, CSS and JavaScript.
- Responsive layout for desktop, tablet and mobile.
- No external libraries or tracking scripts.
- No database, login or backend.
