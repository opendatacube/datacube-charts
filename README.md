# Open Data Cube Helm Charts

[![CI](https://github.com/opendatacube/datacube-charts/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/opendatacube/datacube-charts/actions/workflows/lint.yml)
[![Artifact HUB](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/datacube-charts)](https://artifacthub.io/packages/search?repo=datacube-charts)
[![Publish charts](https://github.com/opendatacube/datacube-charts/actions/workflows/publish.yml/badge.svg)](https://github.com/opendatacube/datacube-charts/actions/workflows/publish.yml)

This repository hosts the Open Data Cube Helm charts.

## Usage

[Helm](https://helm.sh) must be installed to use the charts.
Please refer to Helm's [documentation](https://helm.sh/docs/) to get started.

```console
helm repo add datacube-charts https://opendatacube.github.io/datacube-charts/charts/
helm repo update
helm install RELEASE-NAME datacube-charts/<chart-name>
```

The latest chart versions are listed on the
[GitHub releases page](https://github.com/opendatacube/datacube-charts/releases)
and on [Artifact Hub](https://artifacthub.io/packages/search?org=opendatacube).
Available configuration values are documented in each chart's `values.yaml`.


## Contributing

The source code of all [ODC](https://www.opendatacube.org/) [Helm](https://helm.sh) charts can be found on GitHub: <https://github.com/opendatacube/datacube-charts/>

<!-- Keep full URL links to repo files because this README syncs from main to gh-pages.  -->
We'd love to have you contribute!

## License

<!-- Keep full URL links to repo files because this README syncs from main to gh-pages.  -->
[Apache 2.0 License](https://github.com/opendatacube/datacube-charts/blob/main/LICENSE).

## Helm charts build status

[![Publish charts](https://github.com/opendatacube/datacube-charts/actions/workflows/publish.yml/badge.svg)](https://github.com/opendatacube/datacube-charts/actions/workflows/publish.yml)
