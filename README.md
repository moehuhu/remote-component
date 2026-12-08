# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Linting with Oxlint

This project uses [Oxlint](https://oxc.rs) configured via [.oxlintrc.json](./.oxlintrc.json).

- `npm run lint` — check for problems
- `npm run lint:fix` — apply automatic fixes

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled.
