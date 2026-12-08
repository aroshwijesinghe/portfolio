# Arosh Wijesinghe — Portfolio

Interactive personal site for an AI undergraduate at the University of Moratuwa: projects, skills, credentials, and a contact form.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel&logoColor=white)](https://portfoilo-ruddy-two.vercel.app)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-JSX-F7DF1E?logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-3-88CE02?logo=greensock&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

**Live demo:** [portfoilo-ruddy-two.vercel.app](https://portfoilo-ruddy-two.vercel.app)

## What it does

This is the source for [Arosh Nimantha Wijesinghe](https://github.com/aroshwijesinghe)'s personal portfolio. It is a single-page React app for a third-year BSc (Hons) Artificial Intelligence student at the University of Moratuwa. Visitors can read a short bio, scan a skill list, open featured projects, download a CV, and send a message.

Profile copy, skills, projects, education, certifications, leadership notes, and references all live in `src/App.jsx`.

## Screenshots

| Hero | Projects |
| --- | --- |
| ![Hero with portrait, intro, and call-to-action buttons](public/projects/portfolio-hero.png) | ![Projects section with expandable project cards](public/projects/portfolio-projects.png) |

## Key features

- Single-page layout: Home, About, Skills, Projects, Credentials, and Contact
- Typing headline and GSAP split-text intros
- Dark glassmorphism UI with a canvas particle background and a mouse-reactive glow
- Expandable project cards, image galleries, and a screenshot preview
- Progressive images that show a WebP thumbnail before the full asset
- Contact form delivered with EmailJS, plus one-click copy for email and phone
- Downloadable CV (`public/cv.pdf`)
- Responsive layout with a mobile navigation menu
- Hosted on Vercel

The projects section currently features PredictiX, Smart Chair, a river water-level regression study, RAGLab, BulkThreads, Money Balancing, this portfolio, Timeline Studio, Tummy Boy, and Space Odyssey.

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 18 |
| Build | Vite 5 |
| Motion | GSAP (`gsap`, `@gsap/react`) |
| Contact | EmailJS (`@emailjs/browser`) |
| Images | WebP thumbnails via `scripts/generate-thumbnails.py` |
| Hosting | Vercel (`vercel.json`) |

## Getting started

**Requirements:** Node.js 18 or newer (npm is included).

```bash
git clone https://github.com/aroshwijesinghe/portfolio.git
cd portfolio
npm install
npm run dev
```

Vite serves the site at [http://localhost:3000](http://localhost:3000) and opens a browser. `vite.config.js` sets `server.port` to `3000` and `open` to `true`. `npm start` runs the same dev server.

### Production build

```bash
npm run build
npm run preview
```

`npm run build` writes the production bundle to `dist/`. `npm run preview` serves that folder locally (Vite's default preview port is 4173).

### Scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Start the Vite dev server |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |

### Edit the site content

Update these objects at the top of `src/App.jsx`:

- `PROFILE` — name, bio, university, email, phone, GitHub, and LinkedIn
- `SKILLS` — groups shown in the Tech Stack section
- `PROJECTS` — titles, write-ups, tech tags, images, and links
- `EDUCATION`, `CERTIFICATIONS`, `LEADERSHIP_ACTIVITIES`, and `REFERENCES`

Put project screenshots in `public/projects/`. The hero portrait and CV live in `public/` (`profile-cutout.webp`, `cv.pdf`).

To regenerate WebP thumbnails after adding images (the script imports Pillow):

```bash
pip install pillow
python scripts/generate-thumbnails.py
```

## Project structure

```
portfolio/
├── index.html                 # Document shell and meta description
├── package.json               # Scripts and dependencies
├── vite.config.js             # Vite + React, dev server on port 3000
├── vercel.json                # Cache headers for the Vercel deploy
├── public/
│   ├── cv.pdf
│   ├── profile-cutout.webp    # Hero portrait
│   ├── projects/              # Project screenshots
│   └── projects/thumbs/       # Generated WebP thumbnails
├── scripts/
│   └── generate-thumbnails.py
└── src/
    ├── index.jsx              # React entry
    ├── App.jsx                # Layout, content, and interactions
    ├── index.css
    └── components/
        ├── SplitText.jsx      # GSAP character animation
        ├── ProgressiveImage.jsx
        ├── Particles.jsx      # WebGL particles (OGL)
        └── LightPillar.jsx    # WebGL background effect
```

## Deployment

The live site is [portfoilo-ruddy-two.vercel.app](https://portfoilo-ruddy-two.vercel.app). `vercel.json` caches hashed files under `/assets/` for a year and sets `must-revalidate` on every other path. Publishing is the connected Vercel project: push to the linked branch and Vercel builds with `npm run build`.

## License

This project is released under the [MIT License](LICENSE). Copyright (c) 2026 Arosh Wijesinghe.

## Contact

- Email: [aroshwijesingha@gmail.com](mailto:aroshwijesingha@gmail.com) (shown on the site)
- Email: [aroshnimantha386@gmail.com](mailto:aroshnimantha386@gmail.com)
- GitHub: [github.com/aroshwijesinghe](https://github.com/aroshwijesinghe)
- LinkedIn: [linkedin.com/in/arosh-wijesinghe](https://www.linkedin.com/in/arosh-wijesinghe-078423341/)
