# Artvee Node.js Scraper

Welcome to the Artvee Scraper wiki! A powerful Node.js tool for scraping and downloading public domain artwork from [Artvee.com](https://artvee.com/).

## 🎨 Features

- **Smart Filtering** - Search by category, century, orientation
- **Multi-Quality Downloads** - Thumbnail, standard (1800px), high (up to 7000px+)
- **Progress Tracking** - Beautiful visual progress bars with file sizes  
- **Image Compression** - Reduce file sizes by 80%+ with format conversion
- **Auto Retry & Resume** - Robust downloads with exponential backoff
- **Batch Processing** - Concurrent downloads with rate limiting
- **Metadata Export** - Save artwork details as JSON
- **Premium Support** - Full premium account integration

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Run examples
npm run test-scrape          # Scraping demo
npm run test-download        # Download demo
npm run test-compression     # Compression demo
npm run demo-retry-resume    # Retry/resume demo
```

## 📚 Documentation

- **[Installation](Installation)** - Setup and installation guide
- **[Basic Usage](Usage)** - Getting started with scraping
- **[Download Guide](Download-Guide)** - How to download artwork images
- **[API Reference](API-Reference)** - Complete API documentation
- **[Premium Account](Premium-Account)** - Using premium features
- **[Examples](Examples)** - Code examples and use cases
- **[FAQ](FAQ)** - Frequently asked questions
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[Security and Disclosure](Security-and-Disclosure)** - Vulnerability reporting and response process
- **[Release Verification](Release-Verification)** - Verify signed release artifacts
- **[Project Policies](Project-Policies)** - Governance, contribution, and policy links
- **[Upgrade and Compatibility](Upgrade-and-Compatibility)** - Supported versions and safe upgrades
- **[Automation Recipes](Automation-Recipes)** - CI and workflow command recipes

## 🔍 Available Filters

### Categories
abstract, figurative, landscape, posters, illustration, religion, mythology, drawings, still-life, plants-animals

### Centuries
15th, 16th, 17th, 18th, 19th, 20th, 21st century

### Orientations
landscape, portrait, square, panorama

## 📖 Quick Examples

### Scrape Artworks
```javascript
const ArtveeScraper = require('./scraper');
const scraper = new ArtveeScraper();

const results = await scraper.scrapeArtworks({
  category: 'landscape',
  century: '17th-century',
  orientation: 'landscape',
  perPage: 70
});
```

### Download Images
```javascript
await scraper.downloadMultipleArtworks(
  results.artworks,
  './downloads/17th-century',
  {
    quality: 'standard',
    includeDetails: true
  }
);
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## 📄 License

[MIT License](https://github.com/switchlove/Artvee-Node-Scraper/blob/main/LICENSE)

You are free to use, modify, and distribute this code as long as you:
- Give appropriate credit
- Include the original license notice

## ⚠️ Disclaimer

This scraper is for educational purposes. Please respect Artvee.com's terms of service and use responsibly.
