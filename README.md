# React Ecommerce

A fashion e-commerce storefront in React, TypeScript, Redux Toolkit and Tailwind CSS: landing page, shop with filtering, sorting and search, product pages, cart, checkout, order history and user profile, backed by a mock REST API (`json-server`).

> **This project is a copy of [Fashion eCommerce Shop in React](https://github.com/Kuzma02/Fashion-eCommerce-Shop-in-React) by Aleksandar Kuzmanović**, released under the MIT License. The original copyright notice is kept in [LICENSE](LICENSE). The only change in this repository is the demo data in `src/data/db.json`.

## Getting started

```bash
npm install
npm start      # Vite dev server and json-server on src/data/db.json
npm run build  # type-check and production build
```

## Note on the demo API

Authentication is simulated against `json-server`: the client fetches the user list and compares credentials in the browser, and demo passwords are stored in plain text in `db.json`. This is fine for a front-end demo but must be replaced by a real backend with hashed passwords and server-side sessions before any real use.

## Stack

React 18 · TypeScript · Vite · Redux Toolkit · React Router · Tailwind CSS · Headless UI · Axios · json-server

## License

MIT © 2024 Aleksandar Kuzmanović; see [LICENSE](LICENSE).
