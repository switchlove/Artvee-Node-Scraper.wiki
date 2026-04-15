# Automation Recipes

Practical commands for CI, testing, and release workflows.

## Local Quality Gate

```bash
npm run lint
npm test
npm run fuzz
```

## Demo Workflows

```bash
npm run test-scrape
npm run test-download
npm run test-compression
npm run demo-retry-resume
```

## Dependency Hygiene

```bash
npm audit
npm update
```

## Release Preparation

```bash
git checkout main
git pull origin main
npm test
npm version patch --sign-git-tag
git push origin main --tags
```

## Verify Release Artifacts

See:
- [Release Verification](Release-Verification)

## CI Workflow References

- CI:
  - https://github.com/switchlove/Artvee-Node-Scraper/blob/main/.github/workflows/ci.yml
- Security scan:
  - https://github.com/switchlove/Artvee-Node-Scraper/blob/main/.github/workflows/njsscan.yml
- Release:
  - https://github.com/switchlove/Artvee-Node-Scraper/blob/main/.github/workflows/release.yml
