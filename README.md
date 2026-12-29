# Satellite Telemetry

A REST API that stores satellite telemetry, and a web dashboard for viewing, filtering, sorting, adding and deleting it.

| Folder | What it is | Built with |
| --- | --- | --- |
| [`telemetry-backend/`](telemetry-backend/README.md) | The API | Python, FastAPI, in-memory SQLite |
| [`telemetry-frontend/`](telemetry-frontend/README.md) | The dashboard, plus a mock API | React, TypeScript, Vite |

Each folder has its own README with more detail.

**Live demo:** _link to be added_

The demo is the dashboard on its own, with sample data that stays in your browser. It doesn't use the API.

## Run it

You need Python 3.11 or newer, and Node.js 22.12 or newer (22, 24 or 26). The API and the dashboard each need their own terminal. Start both from this folder.

**Terminal 1, the API:**

```sh
cd telemetry-backend
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Terminal 2, the dashboard:**

```sh
cd telemetry-frontend
npm install
npm start
```

Open http://localhost:5173. The list starts empty, so add an entry with the form. The API is at http://localhost:8000, with interactive documentation at http://localhost:8000/docs.

While it runs, the dashboard can also be opened from other devices on the same network, and there is no sign-in. To keep it to your own computer, start it with `npm start -- --host localhost`.

### Run the API with Docker

This replaces terminal 1 and needs only Docker, not Python:

```sh
cd telemetry-backend
docker build -t telemetry-api .
docker run --rm -p 8000:8000 telemetry-api
```

### Run the dashboard without the API

The mock API needs only Node.js and starts with 12 sample entries. If the dashboard is already running, stop it first with Ctrl+C.

```sh
cd telemetry-frontend
npm install
npm run start:mock
```

Then open http://localhost:5173.

## Test it

Neither set of tests needs a running server.

**API**, from `telemetry-backend/` with the virtual environment active:

```sh
python -m pytest
```

The tests cover every endpoint, filtering, pagination and the validation rules. To run them in Docker instead, build the image as above, then run `docker run --rm telemetry-api python -m pytest`.

**Dashboard**, from `telemetry-frontend/` after `npm install`:

```sh
npm test
```

The tests cover the form rules, filtering, sorting, adding, deleting, API failures and the mock API.

A few more tests use the dashboard in a real browser, at desktop and phone sizes. They run against the mock API:

```sh
npx playwright install chromium   # only once: downloads the test browser
npm run test:e2e
```

**By hand**, with both parts running:

1. Submit the form with an altitude of `-5`. The form explains the problem and sends nothing.
2. Add a few valid entries, then filter them and sort by a column heading.
3. Delete an entry and confirm.
4. Stop the API and press **Refresh**. The dashboard says it can't reach the API and offers to try again.

## API endpoints

| Method and path | Purpose |
| --- | --- |
| `GET /telemetry` | List entries, newest first. Optional `satelliteId`, `status`, `limit` and `offset`. |
| `POST /telemetry` | Add an entry. |
| `GET /telemetry/:id` | Get one entry. |
| `DELETE /telemetry/:id` | Delete one entry. |

The [API README](telemetry-backend/README.md) has example requests, status codes and error formats.

## Approach

- **The API is split by job.** Validation, SQL and endpoints are in separate files, so changing the database would only change one of them.
- **Pagination is optional.** `GET /telemetry` returns every entry unless `limit` is given, as the brief asks. The total goes in the `X-Total-Count` header, so the response is a plain list either way.
- **Input is checked twice.** The form gives quick feedback, and the API enforces the same rules for every client.
- **The dashboard's server passes requests on to the API.** The browser only talks to one address, which is why the dashboard also works from a phone.
- **State uses React's own hooks.** One page with one list doesn't need Redux.
- **Filtering and sorting happen in the browser.** That makes them instant and lets part of an ID match. With many thousands of entries, both should move to the API and use its pagination.

## Assumptions

The brief leaves these open:

- **Units:** altitude is in kilometres and velocity in kilometres per second.
- **Status values:** `healthy`, `warning` and `critical`. The brief gives only `healthy` and `critical`, as examples. The API rejects anything else.
- **Time zone:** the dashboard shows and accepts times in UTC. The API reads a timestamp without an offset as UTC.
- **Positive numbers:** 0 is not positive, so an altitude or velocity of 0 is rejected.
- **Storage:** data is kept in memory, as the brief asks, so it is lost when the API restarts.
- **Updates:** the dashboard reloads after adding or deleting an entry, or when you press **Refresh**. It doesn't update by itself.

## Next steps

The brief doesn't ask for these, so they are left out. They would matter most once several people use the dashboard:

- **Sign-in:** anyone who can open the dashboard can add or delete any entry. Accounts and permissions would control who can change what.
- **Live updates:** other people's changes appear only after the list reloads. The API could send changes to every open dashboard as they happen.
- **Request limits:** nothing stops one client from flooding the API. A limit per client would keep it responsive for everyone else.
