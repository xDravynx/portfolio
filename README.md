# xDravynx — Full Stack Developer Portfolio

A responsive, accessible personal portfolio website built with semantic HTML5, CSS3, and vanilla JavaScript. Features a dark/light theme toggle, mobile navigation menu, project showcase, skills breakdown, resume timeline, and direct contact links.

## Features

- **Dark / Light Theme Toggle** — Defaults to dark mode (`data-theme="dark"`) with an interactive toggle button (`#themeToggle`).
- **Responsive Navigation** — Sticky/header nav with a mobile hamburger menu toggle (`#menuToggle`).
- **Featured Projects Grid** — Showcases live demos and GitHub repositories for key full-stack and frontend projects.
- **Tech Stack & Skills** — Organized overview across Frontend, Backend & Data, and Tools & Deployment.
- **Resume & Credentials** — Timeline highlighting internship experience and education, plus a downloadable PDF (`ResumeTech.pdf`).
- **Contact Section** — Direct links for email, GitHub, and LinkedIn.

## Featured Projects

| Project | Description | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **Dynamic Task Manager (CRUD)** | Productivity tracker with categorization, due dates, status filters, and persistent `localStorage` state. | HTML5, CSS3, JavaScript | [GitHub](https://github.com/xDravynx/task-manager) · [Live Demo](https://xdravynx.github.io/task-manager/) |
| **Real-Time Weather Telemetry** | Global city weather lookup displaying live metrics, dynamic icons, and a 5-day forecast with error handling. | React, REST API, CSS Grid | [GitHub](https://github.com/xDravynx/weather-app) · [Live Demo](https://weather-app-k32z.onrender.com) |
| **E-Commerce Storefront** | Responsive product catalog powered by FakeStoreAPI with category filtering and a slide-out cart drawer. | React, Flexbox, State | [GitHub](https://github.com/xDravynx/ecommerce-store) · [Live Demo](https://ecommerce-store-o2e5.onrender.com) |

## Tech Stack

- **Frontend:** HTML5, CSS3 (Flexbox & Grid), JavaScript (ES6+), React, Responsive Design
- **Backend & Data:** Node.js, Express, REST APIs, SQL, LocalStorage
- **Tools & Deployment:** Git, GitHub, Vercel, Render, GitHub Pages, VS Code

## Project Structure

```text
├── index.html        # Main semantic HTML structure
├── styles.css        # Styling, layout grids, and dark/light theme variables
├── script.js         # Theme toggle and mobile menu interactivity
├── ResumeTech.pdf    # Downloadable resume PDF
└── README.md         # Project documentation