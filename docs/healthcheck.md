# Health Check

This document explains how to manually verify that the application's health
endpoint is up and responding correctly.

## Purpose

The health endpoint is a lightweight HTTP route used to confirm that the
application is running and able to serve requests. It is commonly used by
process managers, container orchestrators, and load balancers to determine
whether an instance is healthy.

## Prerequisites

- The application is installed and able to start locally (follow the setup
  instructions in the project [README](../README.md)).
- `curl` is available on your machine (most macOS/Linux systems include it
  by default).

## Starting the App

Start the application using the project's documented startup command (see
the [README](../README.md) for the exact command and any required
environment variables). Note the port the server logs on startup — this is
the `<PORT>` referenced below.

## Verifying the Health Endpoint

Once the app is running, send a request to its health route:

```sh
curl -i http://localhost:<PORT>/health
```

Replace `<PORT>` with the port the application is listening on, and
`/health` with the application's actual health route if it differs (check
the server/router source for the exact path, e.g. `/healthz`,
`/api/health`, or `/status`).

### Expected Result

A healthy instance should respond with:

- An HTTP status code of `200 OK`
- A short body indicating the service is healthy (e.g. `OK`,
  `{"status":"ok"}`, or similar, depending on the implementation)

Example output:

```
HTTP/1.1 200 OK
Content-Type: application/json

{"status":"ok"}
```

## Troubleshooting

If the health check does not return a successful response, check the
following:

- **Connection refused**: The app may not be running, or it may be
  listening on a different port than expected. Check the application logs
  for the actual port and confirm the process is still running.
- **404 Not Found**: The health route path may differ from `/health` in
  this codebase. Search the server/router source for the registered health
  route and use that path instead.
- **5xx errors**: The application started but is failing internally (e.g.
  a dependency such as a database is unreachable). Check the application
  logs for error details.
- **Hangs / no response**: The process may be starting up, blocked, or
  stuck. Wait for startup to complete and retry, or check for errors in the
  startup logs.
