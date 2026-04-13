# Image Compression Guide

Complete guide to compressing downloaded artwork images.

## Overview

The image compression feature uses the `sharp` library to reduce file sizes while maintaining quality. This is perfect for:

- **Web optimization** - Faster page loads
- **Storage savings** - Reduce disk space usage
- **Bandwidth** - Lower transfer costs
- **Archiving** - Store more images efficiently

## Installation

Image compression requires the optional `sharp` package:

```bash
npm install sharp
```

## Basic Usage

### Simple Compression

```javascript
const scraper = new ArtveeScraper();

// Download with 80% quality (default)
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true
});
```

### Custom Quality

```javascript
// High compression (smaller files)
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: {
    quality: 60  // 1-100, default: 80
  }
});

// Light compression (better quality)
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: {
    quality: 90
  }
});
```

## Compression Options

### Quality Levels

| Quality | File Size | Use Case | Quality Loss |
|---------|-----------|----------|--------------|
| 100 | ~85% of original | Reference/archival | Minimal |
| 90 | ~28% of original | High quality web | Very slight |
| 80 | ~18% of original | **Recommended** | Slight |
| 70 | ~14% of original | Good web quality | Noticeable |
| 60 | ~11% of original | Aggressive compression | Moderate |
| 50 | ~9% of original | Maximum compression | Significant |

### Format Conversion

```javascript
// Convert to WebP (best compression)
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: {
    format: 'webp',
    quality: 85
  }
});

// Convert to PNG (lossless)
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: {
    format: 'png',
    quality: 90
  }
});

// Keep JPEG format
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: {
    format: 'jpeg',
    quality: 80,
    progressive: true  // Progressive JPEG
  }
});
```

### Format Comparison

| Format | Compression | Browser Support | Best For |
|--------|-------------|-----------------|----------|
| **JPEG** | Good | Universal | Photos, complex images |
| **PNG** | Fair | Universal | Graphics, transparency |
| **WebP** | Excellent | Modern browsers | Web optimization |

### Resizing

Resize images while compressing to maximize space savings:

```javascript
// Resize to 1200px width (maintains aspect ratio)
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: {
    quality: 80,
    width: 1200
  }
});

// Resize by height
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: {
    quality: 80,
    height: 800
  }
});

// Resize to fit within dimensions
await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: {
    quality: 80,
    width: 1920,
    height: 1080
  }
});
```

### Size Savings by Dimension

| Dimensions | File Size | Savings from 1800px |
|------------|-----------|---------------------|
| 1800px (original) | 330 KB | 0% |
| 1200px | 147 KB | 55% |
| 800px | 68 KB | 79% |
| 400px | 20 KB | 94% |

## Compression Options Reference

```javascript
compressionOptions: {
  format: 'jpeg',      // 'jpeg', 'png', 'webp', or null (keep original)
  quality: 80,         // 1-100 (default: 80)
  width: 1200,         // Resize width in pixels
  height: 800,         // Resize height in pixels
  progressive: true    // Progressive JPEG encoding (default: true)
}
```

## Batch Compression

Compress multiple artworks:

```javascript
await scraper.downloadMultipleArtworks(
  results.artworks,
  './downloads',
  {
    compress: true,
    compressionOptions: {
      quality: 75,
      width: 1600
    },
    showProgress: true
  }
);
```

## Standalone Compression

Compress existing images:

```javascript
const result = await scraper.compressImage(
  './input.jpg',
  './output.jpg',
  {
    quality: 80,
    format: 'webp'
  }
);

console.log(`Original: ${result.originalSizeFormatted}`);
console.log(`Compressed: ${result.compressedSizeFormatted}`);
console.log(`Savings: ${result.savingsPercent}%`);
```

## Compression Statistics

When compressing, you'll receive detailed statistics:

```javascript
const result = await scraper.downloadArtwork(artwork, './downloads', {
  compress: true,
  compressionOptions: { quality: 80 }
});

if (result.compressed && result.compression) {
  console.log(result.compression);
  // {
  //   success: true,
  //   originalSize: 1893538,
  //   compressedSize: 338051,
  //   originalSizeFormatted: '1.81 MB',
  //   compressedSizeFormatted: '330.12 KB',
  //   savings: 1555487,
  //   savingsFormatted: '1.48 MB',
  //   savingsPercent: '82.1'
  // }
}
```

## Real-World Examples

### Web Gallery

For a web gallery, balance quality and size:

```javascript
await scraper.downloadMultipleArtworks(artworks, './gallery', {
  compress: true,
  compressionOptions: {
    quality: 85,
    width: 1920,
    format: 'webp'
  }
});
```

**Result:** 80-85% file size reduction with excellent quality

### Thumbnail Generation

Create thumbnails for image grids:

```javascript
await scraper.downloadArtwork(artwork, './thumbnails', {
  compress: true,
  compressionOptions: {
    quality: 75,
    width: 400
  }
});
```

**Result:** 95-98% file size reduction

### Archival Storage

Maximize quality while still saving space:

```javascript
await scraper.downloadMultipleArtworks(artworks, './archive', {
  compress: true,
  compressionOptions: {
    quality: 95,
    progressive: true
  }
});
```

**Result:** 25-40% file size reduction with minimal quality loss

### Mobile Optimization

Optimize for mobile devices:

```javascript
await scraper.downloadMultipleArtworks(artworks, './mobile', {
  compress: true,
  compressionOptions: {
    quality: 70,
    width: 800,
    format: 'webp'
  }
});
```

**Result:** 90% file size reduction, perfect for mobile apps

## Best Practices

1. **Start with quality 80:** Good balance of size vs quality
2. **Use WebP for web:** Best compression for modern browsers
3. **Resize when possible:** Most effective size reduction
4. **Test quality levels:** View compressed images to find your sweet spot
5. **Avoid quality below 60:** Visible quality degradation
6. **Enable progressive JPEG:** Better perceived loading
7. **Keep originals:** Compress copies, not originals

## Troubleshooting

### Sharp Not Installed

```
Error: Image compression requires the 'sharp' package
```

**Solution:** Install sharp: `npm install sharp`

### Large Files Still Large

Some images don't compress well. Try:
- Lower quality (60-70)
- Resize dimensions
- Convert to WebP format

### Quality Too Low

If compressed images look poor:
- Increase quality (85-95)
- Reduce compression on complex images
- Keep original format instead of converting

## Performance

- **Compression speed:** ~100-200ms per image
- **Memory usage:** Low (streaming processing)
- **CPU usage:** Moderate during compression
- **Concurrent:** Safe to compress multiple files

## See Also

- [Download Guide](Download-Guide.md) - Image download options
- [API Reference](API-Reference.md) - Complete API documentation
- [Examples](../examples/compression.js) - Compression examples
