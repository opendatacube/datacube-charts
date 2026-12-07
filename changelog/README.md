# Changelog Viewer

Use the [Changelog Viewer from Grafana Community](https://github.com/grafana-community/helm-charts/tree/main/changelog),
with a few tweaks to match the repository layout we use.

To pick up releases, the release name/tag must be:

    <chart-name>-<version>

For example: `datacube-explorer-0.11` or `datacube-ows-0.4`.

To display a neat list of changes, this page loads and processes the release notes
from the GitHub release. It takes listed changes following the "What's Changed" heading,
and only prints ones of the form:

    * [chart-name] Change description here by @username

The change description/username etc can be anything, but, the `[chart-name]` must
match the chart being released.
