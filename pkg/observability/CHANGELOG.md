# observability

## 2.4.5

### Patch Changes

- b49019d: set the `catalog.cattle.io/certified` chart annotation explicitly so the extension card does not get the Third-Party tag

## 2.4.4

### Patch Changes

- 5cc63ce: keep the extension namespace, its configuration and the ClusterRepo on chart upgrade

## 2.4.3

### Patch Changes

- 01f5a03: fix release process

## 2.4.2

### Patch Changes

- 7dded19: only create namespace if it doesn't exist

## 2.4.1

### Patch Changes

- 1178b97: Discover agent cluster names from explicitly referenced Secrets when ConfigMap discovery is unavailable.
  Preserve the Rancher display-name fallback when ConfigMap discovery fails and no agent Deployment is found.
- c3afa62: Add silencing permissions

## 2.4.0

### Minor Changes

- 02c5e26: drop custom resource configuration

## 2.3.4

### Patch Changes

- bc8c6b1: Add otelmappings permissions to the instance admin

## 2.3.3

### Patch Changes

- 906b5fa: use configmap to find cluster name

## 2.3.2

### Patch Changes

- 79384fc: various bugs

## 2.3.1

### Patch Changes

- c60a351: fix upgrade

## 2.3.0

### Minor Changes

- 40f86b3: declarative resource initialization

## 2.2.10

### Patch Changes

- 8f1969e: Adds additional permissions to role templates for using Liz, the AI Agent

## 2.2.9

### Patch Changes

- b07fd49: Fix bug where health state badges show UNKNOWN health state when the extension is not fully configured

## 2.2.8

### Patch Changes

- 5fd6253: use direct calls to observability

## 2.2.7

### Patch Changes

- da14a9d: fix helm manifests

## 2.2.6

### Patch Changes

- 2577a4c: Add upgrade action

## 2.2.5

### Patch Changes

- c73bd74: Improve test coverage
- 9f4d103: UI improvements

## 2.2.4

### Patch Changes

- 48b68ef: Allow non-admin access to health status

## 2.2.3

### Patch Changes

- f38fe3a: fix clean install

## 2.2.2

### Patch Changes

- 4ece604: Release RBAC

## 2.2.1

### Patch Changes

- c2ded40: Use new CRD for full SUSE Observability URL

## 2.2.0

### Minor Changes

- 66f3f3b: Fetch observability data directly using CORS

## 2.1.5

### Patch Changes

- 1d34e7f: Add recommended access RoleTemplate

## 2.1.4

### Patch Changes

- e8fa25f: Drop builtin flag from RoleTemplates
  Include project and cluster Observer RoleTemplates

## 2.1.3

### Patch Changes

- cb2a4c0: Drop builtin flag from RoleTemplates

## 2.1.2

### Patch Changes

- fb3c813: Update the MonitorTab to fetch the `resource` data if the prop data is missing (mitigates https://github.com/rancher/dashboard/issues/14321)

## 2.1.1

### Patch Changes

- ee1a46b: Provision Role Templates from Helm chart

## 2.1.0

### Minor Changes

- 2ad9357: Provision RoleTemplates for RBAC

## 2.0.1

### Patch Changes

- ebd7f67: Drop the unsupported definition of `ProductOptions.label` field from `product.ts`.

## 2.0.0

### Major Changes

- f1941b8: Migrate SUSE Observability UI extension to be vue3 compliant.

  The new version of the extension is available at rancher@2.10.0.

## 1.0.1

### Patch Changes

- 0cd6f20: Delete not used `ObservabilityClusterCard.data.healthy` field
- 6be628b: Addresses the inconsistent product wording.

## 1.0.0

### Major Changes

- b0a6748: General availability release of SUSE Observability UI Extension for Rancher:
  - Removed Tech preview from the description
  - Renamed (most) StackState references to SUSE Observability
  - Install the suse-observability charts repo on "Install" button click

### Patch Changes

- d0d510f: Configure automated version and publishing using github CI
