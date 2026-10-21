# Releases and artifact verification

## Published artifacts

The repository-level [`artifacts.json`](https://github.com/public-edge/public-edge-manager/blob/main/artifacts.json)
is the machine-readable declaration of what the project may publish:

| Artifact | Location | Platform |
| --- | --- | --- |
| Controller image | `ghcr.io/public-edge/public-edge-manager` | `linux/amd64` |
| RouterOS authority | `ghcr.io/public-edge/routeros-authority` | `linux/arm/v7` |
| Helm chart | `oci://ghcr.io/public-edge/charts/public-edge-manager` | Kubernetes |
| Signed manifest and chart archive | [GitHub Releases](https://github.com/public-edge/public-edge-manager/releases) | JSON / tgz |

CI rejects version disagreement, missing build sources, missing signing methods,
or a release workflow that no longer publishes a registered artifact.

## Verify a release

```sh
VERSION=0.8.3
gh release download "v${VERSION}" \
  --repo public-edge/public-edge-manager \
  --pattern 'release-manifest.json*' \
  --pattern "public-edge-manager-${VERSION}.tgz*"

sha256sum -c release-manifest.json.sha256
sha256sum -c "public-edge-manager-${VERSION}.tgz.sha256"

cosign verify-blob \
  --bundle release-manifest.json.bundle.json \
  --certificate-identity-regexp '^https://github.com/public-edge/public-edge-manager/.github/workflows/release.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  release-manifest.json
```

Read the immutable identities produced by the release:

```sh
jq -r '.artifacts[] | [.id, .reference] | @tsv' release-manifest.json
```

Verify the controller image by digest:

```sh
IMAGE=$(jq -r '.artifacts[] | select(.id == "controller-image") | .reference' release-manifest.json)

cosign verify \
  --certificate-identity-regexp '^https://github.com/public-edge/public-edge-manager/.github/workflows/release.yml@refs/tags/v' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  "${IMAGE}"
```

Deploy immutable digests in production and preserve the release manifest with
the deployment evidence.
