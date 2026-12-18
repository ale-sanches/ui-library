# UI Library

A reusable UI component library for [Vue 3](https://vuejs.org/).

This repository is currently at the **project-scaffold** stage: it provides a working
Vue 3 + TypeScript + Vite setup that can be installed, run, and built. Library
components, design tokens, and the npm package build will be introduced in later tasks.

## Tech stack

- [Vue 3](https://vuejs.org/) with the Composition API
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/)
- `<script setup>` for components
- Package manager: **npm**

## Requirements

- Node.js `^20.19.0 || >=22.12.0`
- npm

## Getting started

Install dependencies:

```bash
npm install
```

## Scripts

| Command           | Description                                                        |
| ----------------- | ------------------------------------------------------------------ |
| `npm run dev`     | Start the Vite dev server (default: http://localhost:5173/)        |
| `npm run build`   | Type-check with `vue-tsc`, then build a production bundle to `dist/` |
| `npm run preview` | Serve the production build locally                                 |

## Project structure

```
.
├── index.html          # Vite entry point
├── src/
│   ├── main.ts         # App bootstrap
│   ├── App.vue         # Minimal host component (<script setup lang="ts">)
│   └── vite-env.d.ts   # Vite client type reference
├── vite.config.ts      # Vite + Vue plugin configuration
├── tsconfig.json       # TypeScript configuration
└── package.json
```

## Troubleshooting

### `npm install` fails with a TLS / certificate error

In environments that route npm traffic through a corporate proxy using an internal
certificate authority, Node can fail to verify the registry certificate
(`UNABLE_TO_GET_ISSUER_CERT_LOCALLY`). Point Node at the internal CA for the install.
On a macOS machine where the CA is already in the keychain:

```bash
security find-certificate -c "OZON IT TLS CA" -p > /tmp/corp-ca.pem
security find-certificate -c "OZON Root CA 1" -p >> /tmp/corp-ca.pem
NODE_EXTRA_CA_CERTS=/tmp/corp-ca.pem npm install
```

Once dependencies are installed, `npm run dev`, `npm run build`, and `npm run preview`
run offline and do not require this.
