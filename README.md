# Budget Tracker Demo

Public demo of Budget Tracker with sample data. Data resets on refresh.

- **Live demo:** https://cleartrackapps.com/budget-tracker-demo/
- **Full app repo:** https://github.com/rapunzlnflt-afk/budget-tracker (changes there do not sync here)

## Rules to keep

- The demo uses its own database (`BudgetTrackerDB_demo`) and the `btDemo:` storage prefix, and resets only those. All CleartrackApps apps and demos share the cleartrackapps.com origin, so they share one browser storage area. Never touch the full app's names.

## Release

When a change mirrors an app release, set the "Version" label on the Settings page (`settings-about-version` in `index.html`) to the app's version number.

Push to `master`. GitHub Pages deploys it.
