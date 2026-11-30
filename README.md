# VisionSector Frontend

**A React dashboard for inspecting the visual memory used by VisionSector.**

The frontend connects the Android recognition project to its VSHub knowledge service. It provides a project landing page and a dashboard for browsing modules, inspecting their encoder configuration, and reviewing learned classes and sample counts.

> Publication status: this repository currently contains documentation. The implementation described below has been inspected in the local project; source files have not yet been published here. Run instructions apply once that source is available.

## Implemented workflows

- Landing page with backend availability status and an Android APK download link.
- Searchable module catalog with public/private metadata.
- Module details: encoder filename, VSA statistics filename, artifact directory, and Rademacher seed.
- Class table with archetype names, identifiers, and accumulated sample counts.
- Loading, empty, and API error states.
- Module deletion with an explicit typed confirmation.

The dashboard displays stored representations and metadata. It does not run neural inference or train models in the browser. The current UI is in Italian.

## Architecture

```text
React dashboard -- HTTP / JSON --> VSHub REST API --> PostgreSQL
                                         |
                                         +--> model and statistics files

Android application <---- module bundles and artifacts ---- VSHub
```

The frontend uses React state and the browser Fetch API. The home and dashboard views are selected in application state; no client-side router is required by the inspected implementation.

## Stack

React 19, Vite 8, JavaScript/JSX, CSS, and Oxlint. Dependencies are recorded in `package.json` and `package-lock.json`.

## Local development

Prerequisites: source checkout, npm, a Node.js version satisfying the pinned Vite package (the inspected installation declares `^20.19.0 || >=22.12.0`), and a running VSHub backend.

```bash
npm ci
npm run dev
```

Open the URL printed by Vite. The development configuration proxies `/api` to `http://localhost:8080`.

If the backend is deployed under the Tomcat context `/VSHub`, create a local `.env.local`:

```dotenv
VITE_API_BASE_URL=http://localhost:8080/VSHub
```

The client appends `/api/v1`; do not include that suffix in the variable. Restart Vite after changing it. For a cross-origin backend, allow the frontend origin through the backend's `VSHUB_ALLOWED_ORIGINS` setting.

## API used by the UI

| Method | Path relative to /api/v1 | Use |
| --- | --- | --- |
| GET | `/status` | Availability indicator |
| GET | `/modules` | Module catalog |
| GET | `/modules/{id}/bundle` | Metadata and learned classes |
| DELETE | `/modules/{id}` | Delete the selected module |

A module's public/private label is metadata. It is not evidence of authentication or access control.

## Build and deployment

```bash
npm run lint
npm run build
npm run preview
```

The production output is `dist/`. Configure the API base URL at build time, or serve the frontend behind a reverse proxy that routes `/api` to VSHub. The Vite development proxy does not become part of the static build.

The landing page expects an APK at `/download/vision-sector-1.0.apk`. That path must be provided by the deployment; a download link alone does not establish that a release is available.

## Source layout

| Path | Responsibility |
| --- | --- |
| `src/App.jsx` | API calls, landing page, dashboard, and deletion dialog |
| `src/main.jsx` | React entry point |
| `src/index.css` | Application styling |
| `src/assets/` | Visual assets |
| `vite.config.js` | React plugin and development API proxy |

## Related projects and scope

- [Android application](https://github.com/ant-ctrl-win/vsa-vision-sector)
- [VSHub backend](https://github.com/ant-ctrl-win/VisionSector-VSHub)

This is a prototype management interface. Authentication and authorization are not implemented in the inspected frontend/backend path; deploy it in a controlled environment until server-side access controls are provided. Typed deletion confirmation protects against accidental clicks, not unauthorized API calls.

No project license is currently included.
