# Media Directory

This directory contains images and media assets for the TouchForm AI website.

## Required Files

### Logo
- **File**: `logo.png`
- **Location**: `media/logo.png`
- **Usage**: 
  - Header (top left corner)
  - Footer (bottom center)
- **Recommended specs**:
  - Format: PNG with transparent background
  - Height: 80-120px (will be scaled to 40px in header, 32px in footer)
  - Width: Proportional to height
  - Color: Should work well with burgundy (#6b1200) theme

### Optional Files
- `og-image.jpg` - Open Graph image for social media sharing (1200x630px recommended)
- `favicon-32x32.png` - Favicon for browsers
- `favicon-16x16.png` - Small favicon
- `apple-touch-icon.png` - iOS home screen icon (180x180px)

## Adding Your Logo

1. Save your logo as `logo.png` in this directory
2. The logo will automatically appear in:
   - Top left corner of the header (next to "TouchForm AI" text)
   - Bottom of the footer (inverted to white)

## Notes

- The footer logo is automatically inverted to white using CSS filters
- Logo images use `object-fit: contain` to maintain aspect ratio
- Transparent backgrounds work best for the logo
