# Release Verification

This page shows how to verify published release artifacts.

## Download Artifacts

From a GitHub release, download:
- `artvee-node-scraper-<version>.tgz`
- `artvee-node-scraper-<version>.tgz.sig`
- `artvee-node-scraper-<version>.tgz.pem`
- `SHA256SUMS`
- `SHA256SUMS.sig`
- `SHA256SUMS.pem`

## Install Cosign

- https://docs.sigstore.dev/cosign/system_config/installation/

Optional trust-root refresh:

```bash
cosign initialize
```

## Verify Package Signature

```bash
cosign verify-blob \
  --certificate artvee-node-scraper-<version>.tgz.pem \
  --signature artvee-node-scraper-<version>.tgz.sig \
  --certificate-identity-regexp "^https://github.com/switchlove/Artvee-Node-Scraper/.github/workflows/release.yml@refs/tags/v.*$" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  artvee-node-scraper-<version>.tgz
```

## Verify Checksum File Signature

```bash
cosign verify-blob \
  --certificate SHA256SUMS.pem \
  --signature SHA256SUMS.sig \
  --certificate-identity-regexp "^https://github.com/switchlove/Artvee-Node-Scraper/.github/workflows/release.yml@refs/tags/v.*$" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  SHA256SUMS
```

## Verify Package Checksum

```bash
sha256sum -c SHA256SUMS
```

## Related Docs

- https://github.com/switchlove/Artvee-Node-Scraper/blob/main/.github/RELEASE.md
- https://github.com/switchlove/Artvee-Node-Scraper/blob/main/.github/workflows/release.yml
