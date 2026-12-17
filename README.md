# Driftly — Focus & Productivity Landing Page

Driftly is a responsive SaaS-style landing page concept for a fictional focus-tracking product. It is designed for freelancers and small remote teams, with sections explaining the product, showcasing features, comparing plans, answering FAQs, and inviting visitors to sign up.

This is a **frontend portfolio project** built with React and Vite. The product descriptions and plans are sample marketing content; the page does not connect to a real Driftly service.

## Preview

Run the project locally using the instructions below to explore the landing page.

## Features

- Responsive navigation with a mobile menu
- Hero section with a custom SVG focus illustration
- Feature cards describing focus tracking, interruption logs, reports, and team focus hours
- Three pricing plans (Solo, Team, and Studio)
- Monthly/yearly pricing toggle
- Expandable FAQ accordion
- Email signup form with a client-side confirmation state
- Shared CSS design tokens for colors, typography, and spacing

> **Note:** The signup form is a UI demonstration only. It validates the email field in the browser and displays a confirmation message; it does not submit data to a server or send an email.

## Tech Stack

- **React 18**
- **JavaScript (ES modules)**
- **CSS** — custom styling and responsive layouts
- **Vite 5** — development server and build tooling
- **Google Fonts** — Fraunces and Inter

No component library is used; the interface is built with React components and custom CSS.

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/shivambind594-del/driftly-landing.git
```

### 2. Move into the project directory

```bash
cd driftly-landing
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the development server

```bash
npm run dev
```

Open the local URL shown in your terminal (Vite commonly uses `http://localhost:5173`).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Build the app for production |
| `npm run preview` | Preview the production build locally |

The production build is generated in the `dist/` directory.

## Project Structure

```text
driftly-landing/
├── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Hero.jsx
│   │   ├── Features.jsx
│   │   ├── Pricing.jsx
│   │   ├── Faq.jsx
│   │   └── Footer.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
└── README.md
```

## Customization

- Update the content in the component files under `src/components/`.
- Adjust colors, typography, spacing, and responsive styles in `src/index.css`.
- Update the pricing plan data in `src/components/Pricing.jsx`.

## Developer

**Shivam Bind**

- GitHub: [@shivambind594-del](https://github.com/shivambind594-del)
- Repository: [driftly-landing](https://github.com/shivambind594-del/driftly-landing)

---

Built as a frontend development and portfolio project.
