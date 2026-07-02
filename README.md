buildwatch
==========

Build Status Dashboard

[Demo](http://buildwatch.azurewebsites.net/)

## Running locally

Buildwatch is a static AngularJS application. To view it locally, serve the repository root with any static file server and open `index.html`.

For example, with Python:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

By default the app uses the mock build service in `script/bw/infrastructure/buildService.ts`. The SignalR service is present in `script/bw/infrastructure/signalRBuildService.js`, but is disabled by `SignalRBuildService.isInUse = false`.

## Source layout

- `index.html` wires together the AngularJS modules, styles, templates, and vendor scripts.
- `script/bw/` contains the TypeScript source and generated JavaScript for the dashboard.
- `templates/` contains the AngularJS directive templates.
- `content/` contains the dashboard styles.
