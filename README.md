<p align="center">
  <img src="https://raw.githubusercontent.com/Rai09Tejas/Automatic-Enquiry-Follow-up/main/docs/architecture.svg" width="100%" alt="Club Enquiry Follow-Up architecture" />
</p>

# Club Enquiry Follow-Up

**A small full-stack workflow for collecting enquiries and helping staff follow up at the right time.**

[Source code](https://github.com/Rai09Tejas/Automatic-Enquiry-Follow-up) · [Watch the walkthrough](https://github.com/user-attachments/assets/4a454bed-f1e8-4e28-9dce-7ad24be74563)

> **Project type:** functional prototype / full-stack workflow  
> **Stack:** Go 1.22 · net/http · SQLite · React · Vite

## The workflow

A visitor submits an enquiry for a membership, society day or event. A staff member opens the staff view, reviews new enquiries and marks an item as contacted. New enquiries older than 48 hours are highlighted as needing follow-up.

The focus is a complete vertical slice: browser form, HTTP contract, validation, persistence, and a small staff workflow.

## System shape

- **React + Vite** provide the public enquiry form and staff interface.
- **Go net/http** serves the built client and exposes the JSON API.
- **SQLite** stores the enquiry record and its current contact status.
- **Follow-up due** is derived when the list is requested: an enquiry is due when its status is `New` and its creation time is more than 48 hours old.

## Key design decisions

### Derive time-based state instead of persisting it

The `follow_up_due` value is calculated from `created_at` and `status` while enquiries are listed. That avoids maintaining a separate flag that could become stale when time passes or an enquiry is marked as contacted.

### Keep the deployment footprint small

The Go service uses SQLite and can serve the compiled React client. There is no separate database service to provision for a local demo. The Vite development server proxies `/api` calls to `http://localhost:8080`.

### Validate at the API boundary

The create handler trims submitted values, checks required fields and restricts enquiry types to the supported set. Database writes use parameterised SQL statements.

## API surface

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/enquiries` | Validate and create an enquiry |
| `GET` | `/api/enquiries` | List enquiries and calculate follow-up status |
| `GET` | `/api/enquiry/{id}` | Retrieve one enquiry |
| `PATCH` | `/api/enquiries/{id}` | Mark an enquiry as contacted |
| `POST` | `/api/enquiries/{id}/backdate` | Development helper for demonstrating the 48-hour rule |

The backdate route is a demo/testing helper. It must be removed or protected before any public deployment.

## Run locally

Requirements: Go 1.22+ and Node.js.

### Build and run the React client

~~~~sh
cd client
npm install
npm run build
npm run dev
~~~~

The Vite server prints its local URL. API requests under `/api` are proxied to `http://localhost:8080`.

### Run the Go service

In a second terminal:

~~~~sh
cd server
go run .
~~~~

Open `http://localhost:8080` for the built client and `http://localhost:8080/staff` for the staff view. The SQLite database is created as `server/enquiries.db` when the service is run from the `server` directory.

## Code tour

| Concern | File |
|---|---|
| Server bootstrap and static client hosting | [server/main.go](server/main.go) |
| HTTP routes, validation and status transition | [server/handlers.go](server/handlers.go) |
| SQLite schema and follow-up calculation | [server/db.go](server/db.go) |
| Public form and staff interface | [client/src/main.jsx](client/src/main.jsx) |
| API proxy during frontend development | [client/vite.config.js](client/vite.config.js) |

## Current limitations — important

This is a prototype, not a production-ready enquiry system. The repository currently has these gaps:

- **No staff authentication or authorisation.** The staff page and its API routes are not protected.
- **Email is not sent.** The confirmation action is currently logged to the Go server console.
- **The backdate endpoint is exposed.** It is intended only as a development/demo helper and must be removed or access-controlled before deployment.
- **No spam protection or rate limiting.**
- **No automated tests are currently committed** for validation or the 48-hour rule.
- **SQLite is local-file persistence.** Production deployment would need a backup and operational plan.

The difference between a working demo and a safe production service matters, so these boundaries are explicit.

## Next engineering steps

1. Add staff authentication, authorisation and audit history.
2. Remove the development backdate route from production builds.
3. Implement email delivery with retry and failure tracking.
4. Add tests around validation, status transitions and the 48-hour boundary.
5. Add spam controls, rate limiting, database backups and deployment configuration.
