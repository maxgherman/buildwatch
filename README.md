# buildwatch

Build Status Dashboard

Buildwatch is a browser-based dashboard for monitoring build definitions and
their latest statuses. It stores display preferences in browser local storage,
including selected builds, the number of columns, and whether to show only
broken builds.

## Running locally

Open `index.html` in a browser, or serve the repository root with any static
file server:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`.

The checked-in app runs with a mock build service by default. To use a
SignalR-backed service, enable `BW.Infrastructure.SignalRBuildService.isInUse`
and provide the expected `tfsHub` SignalR endpoint.

[Demo](http://buildwatch.azurewebsites.net/)
