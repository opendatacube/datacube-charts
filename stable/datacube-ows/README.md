# Open Data Cube Web Map Server

[Datacube OWS](https://github.com/opendatacube/datacube-ows), the Open Data Cube Web Map Server renders map tiles using data referenced from an Open Data Cube Database.

This chart installs a auto-scaling deployment of OWS on a Kubernetes cluster. It
requires an initialised ODC Index accessible on a PostgreSQL server.

See [`values.yaml`](values.yaml) for configuration options available with this Helm Chart.

## Source Code

- https://github.com/opendatacube/datacube-ows
- https://github.com/opendatacube/datacube-charts

## Changelog

See the [Changelog](https://opendatacube.github.io/datacube-charts/changelog/?owner=opendatacube&repo=datacube-charts&chart=datacube-ows).

## Upgrading

A major chart version change (like v1.2.3 -> v2.0.0) indicates that there is an incompatible breaking change needing manual actions.

## Configuration

## Service Account configuration

To configure for AWS IAM Roles for Service Accounts you need to specify an annotation for the service account creation (`enabled: True`) or supply an existing service account (`enabled: False`).

In the example below replace the two variables `${...}` with your clusters values.

```
serviceAccount:
  enabled: True
  name: ${service_account_name}
  annotations:
    eks.amazonaws.com/role-arn: ${service_account_role_arn}
securityContext:
  fsGroup: 65534 # For datacube-ows to read Kubernetes and AWS token files
```
