buildwatch
==========

Build Status Dashboard

[Demo](http://buildwatch.azurewebsites.net/)

## Run locally

Buildwatch is a static AngularJS dashboard. No install or build step is required
for the demo mode that is checked in with the repository.

Start any static file server from the repository root, then open `index.html`.
For example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

By default the app uses the mock `BuildService`, which returns sample build
definitions and updates their statuses on a timer. The SignalR-backed service is
present in `script/bw/infrastructure/signalRBuildService.js`, but it is disabled
unless `SignalRBuildService.isInUse` is changed.

## Project layout

- `index.html` loads the dashboard shell and client-side dependencies.
- `script/bw/` contains the AngularJS modules, controllers, directives, and
  build service implementations.
- `templates/` contains directive templates used by the dashboard UI.
- `content/` contains the dashboard stylesheets.
