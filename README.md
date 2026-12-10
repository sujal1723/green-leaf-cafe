# Green Leaf Cafe — demonstration website (static export)

## What this really is
A single-page static site (`index.html`) with inline CSS and JavaScript, hash-based pages (#home, #story, #menu, #gallery, #experience, #reserve, #contact), a procedural Three.js 3D scene, GSAP animation, a filterable demo menu and demo-only forms.
It is NOT a React / Tailwind / React Three Fiber / Framer Motion project, it contains NO real photographs, and the build was NOT tested when this ZIP was made.

## External services (internet required)
- Three.js r128 and GSAP 3.12.5 from cdnjs.cloudflare.com
- Cormorant Garamond and Jost from Google Fonts
To go fully offline, download these files into `public/` and change the `<script>`/`<link>` tags in `index.html`.

## Run
    npm install
    npm run dev
    npm run build
    npm run preview
(Any static server also works, e.g. `npx serve .`)

## Deploy on Vercel
Import the folder as a project: framework "Vite", build command `npm run build`, output directory `dist`.

## Edit the menu
Open `index.html`, find `const ITEMS=[` in the second script. Each row: [filter, category, name, description, price in INR]. Menu content is demonstration only until the owner confirms it.

## Replace images
Put a photo at `public/assets/menu/<item-name>.webp` (lower-case, hyphens, e.g. `classic-cappuccino.webp`). It is layered over the artwork automatically. Gallery tiles use the gallery names the same way (e.g. `latte-art.webp`) — check the `GAL` array. Record each source and licence in IMAGE-CREDITS.md.

## Business information
Address, hours, phone, email, social links and the story text are placeholders in `index.html` and must be replaced with verified details.

## Forms / backend
The reservation and contact forms validate in the browser only and send nothing. Connect them to your own API in the `#rf` and `#cf` submit handlers.
