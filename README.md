# Data Elixir Email Assets

Static assets for Data Elixir email newsletters.

## Purpose

This repository hosts images and other static assets used in Data Elixir email digests. By hosting assets in a dedicated repository, we ensure:

- **Reliability**: Assets won't be accidentally deleted or moved
- **Performance**: Fast delivery via GitHub Pages CDN
- **Version control**: Track changes to assets over time
- **Simplicity**: Free and easy to manage

## Assets

### Logo
- `images/logo-v1.png` - Data Elixir logo (chemistry beakers)

## Usage

Assets are served via GitHub Pages at:
```
https://[username].github.io/data-elixir-email-assets/images/logo-v1.png
```

## Adding New Assets

1. Add file to appropriate directory
2. Use versioned filenames (e.g., `logo-v2.png`, not `logo.png`)
3. Commit and push
4. GitHub Pages will automatically serve the new asset

## Best Practices

- **Never overwrite existing assets** - use versioned filenames
- **Optimize images** before uploading (< 50KB for logos)
- **Use descriptive names** - `footer-logo-v1.png` not `image1.png`
- **Keep organized** - use subdirectories for different asset types

## License

Assets are proprietary to Data Elixir, LLC.
