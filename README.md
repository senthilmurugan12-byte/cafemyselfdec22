# The Brew House — Plain HTML/CSS/JavaScript Website

This is the customer-facing website converted into a plain HTML project. It does not require Next.js, React, npm or a build step.

## Files
- `index.html` — page structure and content
- `styles.css` — responsive design and styling
- `script.js` — menu filters, cart, demo checkout, reservation form and newsletter demo

## Run locally
Open `index.html` in a browser. For a local development server, use VS Code Live Server or run:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## Deploy
Upload these three files to any static hosting service, including Vercel. For Vercel, choose the project folder and use the Other framework preset with no build command and `.` as the output directory (or deploy as a static site).

## Before a real launch
Replace demo contact details, address, map, menu items/prices, business hours and social links. The cart and forms are frontend demonstrations only: they do not persist orders or send reservations. Add a backend/API, database, notification service and a payment provider only after the owner authorizes them. Product photos and web fonts are externally hosted.
