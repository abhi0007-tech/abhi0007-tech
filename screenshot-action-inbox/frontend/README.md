# Screenshot Action Inbox frontend

React and Vite interface for signing in, uploading screenshots, following processing status, reviewing source images, and editing tasks.

Copied from the maintained [Screenshot Action Inbox app](https://github.com/abhi0007-tech/SS-action-Inbox) at [6a19108](https://github.com/abhi0007-tech/SS-action-Inbox/commit/6a19108553aa8604c97018455071d1edf256dd4b). The source, styles, package lockfile, and build/container configuration are included unchanged.

## Run locally

Use Node.js 22 and npm. From this directory:

```powershell
npm.cmd ci
npm.cmd run dev
```

Open [localhost:5173](http://127.0.0.1:5173). On macOS/Linux use `npm`.

Vite proxies `/api` to `http://127.0.0.1:8000`. Start the full backend from the [maintained app's setup guide](https://github.com/abhi0007-tech/SS-action-Inbox/blob/main/docs/DEVELOPMENT.md) on that address. The backend scaffold in this profile repository provides only the foundation and health endpoint; it does not implement the sign-in, upload, or task API required by this frontend.

For the complete app and its coordinated Docker setup, use the maintained repository. The copied Dockerfile and Nginx configuration expect its backend service.

## Build

```powershell
npm.cmd run build
```

The build output is written to `dist/` and is excluded from Git. Keep Groq credentials in the backend environment.

## Source

- `src/main.jsx`: authentication, inbox, uploads, polling, and task interactions.
- `src/styles.css`: responsive styles.
- `vite.config.js`: local development server and API proxy.
- `package-lock.json`: reproducible dependency installation.
