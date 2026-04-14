# Best Practices

Guidelines for responsible and efficient use of the Artvee Scraper.

## Rate Limiting

### Why Rate Limiting Matters

Artvee.com is a free service providing public domain artwork. Please be respectful and avoid overwhelming their servers.

### Recommended Settings

```javascript
const scraper = new ArtveeScraper();

await scraper.downloadMultipleArtworks(
  artworks,
  './downloads',
  {
    delay: 1500,        // 1.5 seconds between downloads
    maxConcurrent: 3,   // Maximum 3 concurrent downloads
    showProgress: true
  }
);
```

### Rate Limiting Guidelines

✅ **DO:**
- Add delays between requests (recommended: **1000-2000ms**)
- Limit concurrent downloads (recommended: **2-3 max**)
- Cache scraped results to avoid repeated requests
- Use `overwrite: false` to skip already-downloaded files
- Download during off-peak hours for large batches
- Monitor your bandwidth usage
- Retry failed downloads with exponential backoff (built-in)

❌ **DON'T:**
- Make rapid-fire requests without delays
- Run multiple scraper instances simultaneously
- Download the entire site in one session
- Ignore HTTP error codes (429, 503)
- Bypass rate limiting mechanisms

## Image Quality Selection

Choose appropriate quality levels for your use case:

### Thumbnail Quality
- **Use for:** Previews, catalogs, quick browsing
- **Resolution:** ~500px
- **File size:** 50-100 KB
- **Download speed:** Fast

```javascript
quality: 'thumbnail'
```

### Standard Quality (Recommended)
- **Use for:** General use, digital viewing, web publishing
- **Resolution:** 1800px
- **File size:** 1-3 MB
- **Download speed:** Moderate
- **Account:** Free

```javascript
quality: 'standard'  // Default
```

### High Quality
- **Use for:** Printing, professional projects, archival
- **Resolution:** 4000-7000px+
- **File size:** 10-30 MB
- **Download speed:** Slow
- **Account:** May require premium

```javascript
quality: 'high'
```

## Storage Optimization

### Use Compression

Reduce storage requirements without visible quality loss:

```javascript
await scraper.downloadArtwork(artwork, './downloads', {
  quality: 'standard',
  compress: true,
  compressionOptions: {
    quality: 80,      // Good balance
    format: 'webp'    // Modern format, best compression
  }
});
```

**Compression Savings:**
- JPEG quality 80: ~80% size reduction
- WebP format: ~85% size reduction
- With resize (1200px): ~99% size reduction

See [Compression Guide](Compression-Guide) for details.

### Organize Downloads

```javascript
// Organize by category and century
const path = `./downloads/${category}/${century}`;

// Organize by artist
const path = `./downloads/by-artist/${artist}`;

// Organize by date downloaded
const path = `./downloads/${new Date().toISOString().split('T')[0]}`;
```

## Error Handling

### Use Built-in Retry

```javascript
const scraper = new ArtveeScraper({
  maxRetries: 3,        // Retry failed downloads
  retryDelay: 1000,     // Starting delay
  enableResume: true    // Resume interrupted downloads
});
```

### Handle Results

```javascript
const summary = await scraper.downloadMultipleArtworks(
  artworks,
  './downloads',
  options
);

console.log(`✓ Successful: ${summary.successful}`);
console.log(`⊘ Skipped: ${summary.skipped}`);
console.log(`✗ Failed: ${summary.failed}`);

// Check failed downloads
summary.results.forEach(result => {
  if (!result.success) {
    console.error(`Failed to download ${result.artwork}: ${result.error}`);
  }
});
```

## Batch Processing

### Process in Chunks

For large collections, process in manageable chunks:

```javascript
async function downloadInChunks(artworks, chunkSize = 50) {
  const scraper = new ArtveeScraper();
  
  for (let i = 0; i < artworks.length; i += chunkSize) {
    const chunk = artworks.slice(i, i + chunkSize);
    
    console.log(`Processing chunk ${Math.floor(i/chunkSize) + 1}...`);
    
    await scraper.downloadMultipleArtworks(
      chunk,
      './downloads',
      {
        delay: 1500,
        maxConcurrent: 2
      }
    );
    
    // Longer delay between chunks
    if (i + chunkSize < artworks.length) {
      console.log('Waiting 10 seconds before next chunk...');
      await new Promise(r => setTimeout(r, 10000));
    }
  }
}
```

### Pagination Strategy

```javascript
async function downloadAllPages(category, maxPages = 10) {
  const scraper = new ArtveeScraper();
  
  for (let page = 1; page <= maxPages; page++) {
    const results = await scraper.scrapeArtworks({
      category,
      page,
      perPage: 70
    });
    
    if (results.artworks.length === 0) break;
    
    await scraper.downloadMultipleArtworks(
      results.artworks,
      `./downloads/${category}/page-${page}`,
      {
        delay: 2000,
        maxConcurrent: 2
      }
    );
    
    // Check if this was the last page
    if (!results.pagination.hasNextPage) break;
    
    // Longer delay between pages
    await new Promise(r => setTimeout(r, 5000));
  }
}
```

## Premium Account Best Practices

### Authentication

```javascript
const scraper = new ArtveeScraper({
  authCookie: process.env.ARTVEE_COOKIE,  // Use environment variables
  headers: {
    'User-Agent': 'Your descriptive user agent'
  }
});
```

### Don't Share Credentials

- Store cookies in environment variables
- Never commit credentials to version control
- Rotate authentication tokens regularly
- Use `.env` files with `.gitignore`

### Premium Features

With premium account:
- Access to highest quality downloads (7000px+)
- Priority download servers
- Extended download limits

See [Premium Account](Premium-Account) guide.

## Caching Results

### Save Scraped Data

```javascript
const fs = require('fs').promises;

async function scrapeAndCache(options, cacheFile) {
  const scraper = new ArtveeScraper();
  
  // Check cache first
  try {
    const cached = await fs.readFile(cacheFile, 'utf-8');
    console.log('Using cached results');
    return JSON.parse(cached);
  } catch (error) {
    // Cache miss, scrape fresh data
  }
  
  // Scrape and cache
  const results = await scraper.scrapeArtworks(options);
  await fs.writeFile(cacheFile, JSON.stringify(results, null, 2));
  
  return results;
}

// Usage
const results = await scrapeAndCache(
  { category: 'landscape', century: '17th-century' },
  './cache/landscape-17th.json'
);
```

## Logging and Monitoring

### Track Progress

```javascript
const summary = await scraper.downloadMultipleArtworks(
  artworks,
  './downloads',
  {
    showProgress: true,  // Visual progress bars
    delay: 1500,
    maxConcurrent: 3
  }
);

// Log summary
console.log(`
Download Summary:
  Total: ${summary.total}
  ✓ Successful: ${summary.successful}
  ⊘ Skipped: ${summary.skipped}
  ✗ Failed: ${summary.failed}
`);

// Save log
await fs.appendFile(
  './downloads.log',
  `${new Date().toISOString()} - ${summary.successful}/${summary.total} successful\n`
);
```

## Legal and Ethical Considerations

### Terms of Service

- All content on Artvee is **public domain**
- Read and respect [Artvee's Terms of Service](https://artvee.com/terms-of-service/)
- Don't redistribute this scraper for malicious purposes
- Credit Artvee when using downloaded images

### Fair Use

- Use for educational, research, or personal projects
- Don't claim ownership of public domain artwork
- Verify public domain status for commercial use
- Respect bandwidth and server resources

### Attribution

When using downloaded artwork:
```javascript
// Metadata includes attribution info
const artwork = results.artworks[0];
console.log(`${artwork.title} by ${artwork.artist || 'Unknown'}`);
console.log(`Source: ${artwork.url}`);
```

## Performance Tips

### Enable Compression

Significantly reduces download time for large images:

```javascript
compress: true,
compressionOptions: {
  quality: 80,
  width: 1200  // Resize for faster downloads
}
```

### Use Appropriate Quality

Don't download high-quality images unless needed:
- Thumbnail: 10x faster than high quality
- Standard: Good balance for most uses
- High: Only when necessary

### Concurrent Downloads

Balance speed with server respect:

```javascript
maxConcurrent: 2  // Conservative, respectful
maxConcurrent: 3  // Good balance (recommended)
maxConcurrent: 5  // Aggressive, use carefully
```

### Resume Interrupted Downloads

Don't re-download if interrupted:

```javascript
const scraper = new ArtveeScraper({
  enableResume: true  // Resume from where it stopped
});
```

## Summary Checklist

Before running large scraping/download operations:

- [ ] Set appropriate delays (1000-2000ms)
- [ ] Limit concurrency (2-3 max)
- [ ] Enable progress tracking
- [ ] Enable compression if storage is concern
- [ ] Use appropriate quality level
- [ ] Enable retry and resume
- [ ] Cache scraped results
- [ ] Monitor error rates
- [ ] Process in chunks if needed
- [ ] Test with small batch first
- [ ] Save logs for monitoring

---

**Remember:** Be respectful, responsible, and grateful for Artvee's free service! 🎨
