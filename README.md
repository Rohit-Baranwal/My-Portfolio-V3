# Rohit Baranwal — Portfolio

Personal portfolio for **Rohit Baranwal**, a Mumbai-based Business Systems
Associate at Hinduja Global Solutions (HGS) | General Mills India, specialising
in C#/.NET, SQL Server, GraphQL/Hasura and workflow automation.

**Live site:** [rohit-baranwal-v3.netlify.app](https://rohit-baranwal-v3.netlify.app/)

![Rohit Baranwal — Business Systems Associate](public/og-image.png)

## About

A single-page React portfolio covering experience, skills, certifications,
and selected projects, with a working contact form powered by EmailJS.

## Tech stack

- **React 19** + **Vite 8**
- Plain CSS with custom properties (no CSS framework)
- **EmailJS** for the contact form (loaded via CDN in `index.html`)
- ESLint with React Hooks and React Refresh plugins
- Deployed on **Netlify**

## Features

- Animated hero with a typewriter role line and count-up metrics
- Starfield canvas background, custom cursor, and scroll progress indicator
- Sections for About, Skills, Experience, Projects, and Contact
- SEO metadata, Open Graph / Twitter cards, and JSON-LD structured data
- Content centralised in `src/data/portfolioData.js`, so copy updates
  don't require touching components

## Getting started

```bash
git clone https://github.com/Rohit-Baranwal/My-Portfolio-V3.git
cd My-Portfolio-V3
npm install
npm run dev
```

Then open the local URL Vite prints (usually `http://localhost:5173`).

## Environment variables

The contact form needs EmailJS credentials. Create a `.env` file in the
project root:

```bash
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

These come from your [EmailJS dashboard](https://dashboard.emailjs.com/).
The site builds and runs without them, but the contact form won't send.
On Netlify, set the same variables under **Site settings → Environment
variables**.

## Scripts

| Command           | What it does                          |
| ----------------- | ------------------------------------- |
| `npm run dev`     | Start the Vite dev server             |
| `npm run build`   | Build for production into `dist/`     |
| `npm run preview` | Preview the production build locally  |
| `npm run lint`    | Run ESLint over the project           |

## Project structure

```
├── index.html              # SEO / Open Graph metadata, font + EmailJS loading
├── public/
│   ├── favicon.svg         # RB_ monogram favicon
│   └── og-image.png        # 1200×630 social preview image
└── src/
    ├── components/         # Nav, Footer, cursor, starfield, section components
    ├── data/               # All portfolio copy and content
    ├── hooks/              # Shared React hooks
    └── styles/             # Global stylesheet
```

## Deployment

The site is deployed on Netlify from this repository. Build command:
`npm run build`, publish directory: `dist`.

## Contact

- Email: [rohit_baranwal@outlook.com](mailto:rohit_baranwal@outlook.com)
- LinkedIn: [linkedin.com/in/rohitbaranwal7](https://linkedin.com/in/rohitbaranwal7)
- GitHub: [github.com/Rohit-Baranwal](https://github.com/Rohit-Baranwal)
