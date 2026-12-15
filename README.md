# Pearls Sickle Cell Initiative: Official Website

The official website of the **Pearls Sickle Cell Initiative**, a nonprofit raising awareness and providing support for people living with sickle cell disease. **Built for the client** and live on their own domain.

**Live site:** [pearlssicklecellinitiative.com](https://www.pearlssicklecellinitiative.com/)

---

## Features

- **Hero and mission**: a clear statement of the initiative's purpose, vision and mission.
- **About us**: an introduction, core focus areas and achievements.
- **About the founder**: biography sections and awards.
- **Upcoming event**: event details with a **live countdown timer** and a call to action.
- **Contact**: a phone link that calls with one tap on mobile.
- A **fully responsive** layout with a dedicated mobile navigation menu.
- A custom SVG icon set built as typed React components, with no icon library needed.
- Optimised fonts and images through Next.js.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS v4 |
| Hosting | Vercel, with a custom domain |

## Project structure

```
src/app/                     # layout (metadata, fonts) and the single-page site
src/components/              # navbar, mobile nav, hero, vision & mission, contact, footer
src/components/about-us/     # intro, core focus, achievements
src/components/about-founder/# bios and awards
src/components/event/        # event details and countdown
src/components/ui/icons/     # custom typed SVG icon components
```

## Running it locally

```bash
git clone https://github.com/Isaacjosh23/pearls-sickle-cell.git
cd pearls-sickle-cell
npm install
npm run dev   # http://localhost:3000
```

---

Built by **Ebhamen Joshua Isaac** · [GitHub](https://github.com/Isaacjosh23) · [LinkedIn](https://www.linkedin.com/in/joshua-ebhamen-4904aa344)
