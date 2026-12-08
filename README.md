# GitHub Pages metrics demo

This standalone demo generates synthetic latency values. Run **Publish
synthetic metrics** from the Actions tab. Leave the input at zero to choose a
random value, or enter a whole number of milliseconds.

Each dispatch stores one `run.json` as an Actions artifact. The workflow reads
the available artifacts and publishes the same dashboard with updated
`history.json`. Results stay in GitHub Actions for 30 days.

[Open the dashboard](https://rjborba.github.io/github-pages-metrics-demo/).
