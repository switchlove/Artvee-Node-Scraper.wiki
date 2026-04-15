# Upgrade and Compatibility

This page explains supported versions and safe upgrade steps.

## Supported Versions

- Active major line: `1.0.x`
- Older lines are unsupported

See canonical policy:
- https://github.com/switchlove/Artvee-Node-Scraper/blob/main/.github/docs/UPGRADE.md

## Safe Upgrade Workflow

1. Review changelog:
   - https://github.com/switchlove/Artvee-Node-Scraper/blob/main/CHANGELOG.md
2. Upgrade package:

```bash
npm install artvee-node-scraper@latest
```

3. Run validation checks:

```bash
npm test
npm run test-scrape
npm run fuzz
```

4. Validate your own integration behavior for filters, downloads, and premium auth flow.

## Package Rename Note

If still using the old package name:

```bash
npm uninstall artvee-scraper
npm install artvee-node-scraper
```

## Upgrade Risks to Watch

- Changed defaults in download behavior
- Dependency major upgrades in CI tooling
- Node version/runtime assumptions in your environment
