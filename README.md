# React Nested Routing

A small React application demonstrating nested routes and dynamic URL parameters with React Router v6 and Vite.

## Getting started

Install Node.js and npm, then run:

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Example routes

| URL | Page |
| --- | --- |
| `/` | Home |
| `/about` | About |
| `/dashboard` | Dashboard navigation |
| `/dashboard/overview` | Dashboard overview |
| `/dashboard/settings` | Dashboard settings |
| `/dashboard/user/1` | User page with a dynamic ID |

The top-level router is in `src/App.jsx`. The dashboard defines its child routes in `src/pages/Dashboard.jsx`, including the `user/:id` parameter.

## Available scripts

- `npm run dev` — start the development server.
- `npm run build` — create a production build.
- `npm run lint` — run ESLint.
- `npm run preview` — preview the production build locally after building.
