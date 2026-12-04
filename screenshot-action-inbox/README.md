# Screenshot Action Inbox

This folder contains the React frontend and the original FastAPI backend foundation for Screenshot Action Inbox.

The complete, maintained application is in **[abhi0007-tech/SS-action-Inbox](https://github.com/abhi0007-tech/SS-action-Inbox)**. Use that repository for the working end-to-end app, current API, tests, storage, and deployment guides.

## Included here

| Directory | Contents |
| --- | --- |
| [frontend](frontend/README.md) | React inbox, sign-in, screenshot uploads, processing status, and task editing |
| [backend](backend/README.md) | FastAPI application factory, configuration, logging, error handling, health endpoint, and foundation tests |
| [docs](docs/design.md) | Original design proposals and implementation plans |

The frontend was copied from maintained-app commit [6a19108](https://github.com/abhi0007-tech/SS-action-Inbox/commit/6a19108553aa8604c97018455071d1edf256dd4b). It requires that app's backend API; the backend foundation here does not provide the authentication, OCR, or task endpoints.

## Run the frontend

Start the maintained backend on `http://127.0.0.1:8000`, then from this repository's root:

```powershell
Set-Location screenshot-action-inbox/frontend
npm.cmd ci
npm.cmd run dev
```

Use Node.js 22. Open [localhost:5173](http://127.0.0.1:5173). See the [frontend guide](frontend/README.md) for build commands and API configuration.

## Design notes

The documents below preserve the original proposal and may differ from the maintained implementation:

- [Architecture and workflow](docs/design.md)
- [Proposed data model](docs/data-model.md)
- [Proposed API contracts](docs/api-contracts.md)
- [Original roadmap](docs/roadmap.md)

Keep private screenshots, credentials, databases, and generated build output out of Git.
