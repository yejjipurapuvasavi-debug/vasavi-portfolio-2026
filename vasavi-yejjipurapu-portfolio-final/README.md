# Vasavi Yejjipurapu — Developer Portfolio

A responsive, scrollable portfolio with editorial typography, an original dark olive and lime palette, ambient Three.js particles, a procedural low-poly guide fallback, keyboard/touch navigation, and seven cinematic project mission pages.

## Run on Windows

1. Install Python 3 if it is not already installed.
2. Extract the ZIP to a folder.
3. Open PowerShell in that folder.
4. Run `python -m http.server 8080`.
5. Visit `http://localhost:8080` in a browser. Stop the server with Ctrl+C.

Google Fonts are loaded from Google Fonts when online; system fallbacks are included. No npm install or build step is required. The `package.json` start script is optional if npm is installed.

## Virtual guide asset status

The portfolio uses a custom procedural Three.js character with professional outfit, ponytail, spectacles, face details, visible eyes, cursor gaze, blink motion, idle movement and section/project poses. It is not a skeletal model and has no imported GLB/GLTF animation clips, true walk cycle or authored wave animation. A suitable rigged fictional female model asset is still required for those capabilities. Three.js is loaded from the CDN; if the CDN is unavailable, the page content remains usable but the 3D scene is not rendered.

## Resume and project details

The supplied DOCX resume is included at `assets/Yejjipurapu_Vasavi_ATS_Resume_Updated.docx`. No PDF was supplied or generated. Export the DOCX to PDF in Word or LibreOffice, then add the exported file to `assets/` and update the Resume section in `src/main.js` to link to it.

## Project mission pages

The Projects section presents seven scroll-revealed mission dossiers. Each “Explore project” link opens a standalone URL in a new tab under `missions/`, with a back-to-projects link. Mission previews embed the available live apps for NEXORA, StudyFlow, EduTrack, PhishLens and CivicFlow. TrustCart and Ticket Queue use small source-based interface studies. The study queue and TrustCart visuals are not screenshots; their labels identify them as repository-based UI studies. Each mission page includes its repository link, and a live link where one was found.

Project descriptions, features and technologies were refreshed from the supplied resume and the public repositories shared by Vasavi. Repository facts checked include the StudyFlow live dashboard, EduTrack landing page, PhishLens and CivicFlow live apps, Ticket Queue README, TrustCart app.py, and the NEXORA live app. No screenshot exports were added; five deployed apps are embedded as live previews. No live endpoint was found for TrustCart or Ticket Queue.

## Project structure

- `index.html` — page shell
- `styles.css` — responsive visual design and motion
- `src/main.js` — section navigation, project content and interactions
- `missions/` — seven independent project detail pages and their shared content script
- `assets/` — supplied portrait and DOCX resume
- `avatar/` — reserved for a future rigged avatar model

### Welcome photo and guide portrait

- `assets/vasavi-photo.jpeg` is the personal photograph used in the welcome hero.
- `assets/guide-avatar.jpeg` is the separate illustrated guide image. It is static. On desktop, a small butterfly pointer flaps and leaves a restrained particle trail; moving near the guide reveals a brighter area of the same image. This is a visual mask, not facial animation or eye tracking. Touch devices retain normal touch behavior and show the illustration without the custom pointer.
- The guide photo is not a rigged GLB/GLTF character. No real walking or clip-based animation is claimed.

### Personal photo reveal and 3D guide

The welcome hero uses two supplied photographs: assets/vasavi-photo.jpeg and assets/vasavi-photo-celebration.jpeg. On fine-pointer desktop devices, a spotlight follows the pointer over the portrait to reveal the second photograph. Mobile shows the professional portrait and disables the custom pointer/reveal.

The separate fictional guide is a procedural Three.js 3D character built from geometry. Its eyes follow pointer movement and blink, and its head/body idle and section/project poses move. It is not a rigged GLB/GLTF model and has no true walk clip. The prior illustrated avatar image is retained only as a reference asset.
