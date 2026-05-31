# TouchForm AI Website

A modern, responsive website for TouchForm AI - The premiere robotics manipulation data platform.

## Features

- 🎨 **Modern Design** - Clean, professional layout with burgundy (#6b1200) and light gray (#f6f5ec) color scheme
- 📱 **Fully Responsive** - Works beautifully on all devices (desktop, tablet, mobile)
- ⚡ **Fast & Lightweight** - Static HTML/CSS/JS for optimal performance
- 🎯 **SEO Optimized** - Complete meta tags, structured data, and semantic HTML
- ✨ **Smooth Animations** - Subtle fade-in effects and hover interactions
- 📧 **Contact Page** - Easy-to-use contact page with email button

## Project Structure

```
touchform_site/
├── index.html              # Landing page
├── contact.html            # Contact page
├── README.md              # This file
├── styles/
│   └── main.css           # Main stylesheet with TouchForm AI branding
├── scripts/
│   └── main.js            # JavaScript for interactivity
├── media/                 # Images and media files (add your own)
└── docs/                  # Additional documentation
```

## Color Scheme

The website uses TouchForm AI's brand colors:

- **Primary (Burgundy)**: `#6b1200` - Used for headers, buttons, and accents
- **Secondary (Light Gray)**: `#f6f5ec` - Used for backgrounds and contrast
- **Text**: `#1a1a1a` - Primary text color
- **Text Light**: `#4a4a4a` - Secondary text color

## Pages

### Home Page (`index.html`)
- Hero section with company motto: "The premiere robotics manipulation data platform"
- Features section highlighting key benefits
- Call-to-action section encouraging visitors to contact

### Contact Page (`contact.html`)
- Email contact button: `info@touchform.ai`
- Information cards for different inquiry types
- Clean, focused layout

## Setup Instructions

### 1. Add Your Logo

**Important**: Add your logo file to the `media/` directory:

1. Save your logo as `media/logo.png`
2. Recommended specs:
   - Format: PNG with transparent background
   - Height: 80-120px (will be auto-scaled)
   - Should work well with burgundy theme

The logo will appear in:
- **Header**: Top left corner (40px height)
- **Footer**: Bottom center, inverted to white (32px height)

### 2. Local Development

To view the website locally, start a simple HTTP server:

```bash
# Using Python 3
python3 -m http.server 8000

# Or using Python 2
python -m SimpleHTTPServer 8000
```

Then visit: `http://localhost:8000`

**Note:** Simply opening the HTML files directly in a browser will work, but using a local server is recommended for the best experience.

### 2. Add Your Media

Add images to the `media/` directory:
- Company logo
- Product screenshots
- Team photos
- Any other visual assets

Update the HTML files to reference your images.

### 3. Customize Content

Edit the HTML files to update:
- Company information
- Feature descriptions
- Contact details
- Any other content specific to your needs

## Customization

### Changing Colors

Edit `styles/main.css` and modify the CSS variables in the `:root` section:

```css
:root {
    --color-primary: #6b1200;    /* Your primary color */
    --color-secondary: #f6f5ec;  /* Your secondary color */
    /* ... other variables ... */
}
```

### Adding Pages

1. Create a new HTML file (e.g., `about.html`)
2. Copy the header and footer from existing pages
3. Add your content in the `<main>` section
4. Update navigation links in all pages

### Modifying Layout

The website uses CSS Grid and Flexbox for layout. Key sections:
- `.hero` - Hero section styling
- `.features-grid` - Feature cards layout
- `.contact-card` - Contact page card
- `.info-grid` - Information cards layout

## Deployment

### Option 1: GitHub Pages

1. Create a GitHub repository
2. Push your code to the repository
3. Go to Settings > Pages
4. Select your branch and save
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Option 2: Netlify

1. Sign up at [Netlify](https://www.netlify.com)
2. Drag and drop your `touchform_site` folder
3. Your site will be live instantly with a custom URL
4. Optional: Connect a custom domain

### Option 3: Vercel

1. Sign up at [Vercel](https://vercel.com)
2. Import your Git repository or upload files
3. Deploy with one click
4. Optional: Add a custom domain

### Option 4: Traditional Web Hosting

1. Use FTP/SFTP to upload files to your web server
2. Ensure all files maintain their directory structure
3. Point your domain to the hosting provider

## Browser Compatibility

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

The website is optimized for performance:
- Minimal CSS and JavaScript
- No external dependencies (except Google Fonts)
- Lazy loading for animations
- GPU-accelerated transitions
- Responsive images

## SEO Features

- Complete meta tags (title, description, keywords)
- Open Graph tags for social media sharing
- Twitter Card support
- Structured data (JSON-LD)
- Semantic HTML5 markup
- Proper heading hierarchy

## Accessibility

- Semantic HTML elements
- Proper ARIA labels where needed
- Keyboard navigation support
- Sufficient color contrast
- Responsive text sizing

## Contact Information

For questions or support regarding TouchForm AI:
- Email: info@touchform.ai
- Website: https://touchform.ai

## License

© 2026 TouchForm AI. All rights reserved.

## Development Notes

### Adding New Features

1. Update HTML structure in the relevant page
2. Add corresponding CSS in `styles/main.css`
3. Add any JavaScript functionality in `scripts/main.js`
4. Test on multiple devices and browsers

### Best Practices

- Keep the design clean and professional
- Maintain consistent spacing using CSS variables
- Use the brand colors consistently
- Test all links and buttons
- Optimize images before adding them
- Keep file sizes small for fast loading

## Troubleshooting

### Styles Not Loading
- Check that CSS file path is correct
- Clear browser cache
- Ensure you're using a local server (not file://)

### JavaScript Not Working
- Check browser console for errors
- Ensure script is loaded after DOM content
- Verify file paths are correct

### Fonts Not Loading
- Check internet connection (Google Fonts requires internet)
- Verify font URLs in HTML head section
- Consider downloading fonts locally for offline use

## Future Enhancements

Potential additions for future versions:
- Blog/News section
- Product showcase page
- Team/About page
- Case studies/Portfolio
- Newsletter signup
- Live chat integration
- Multi-language support

## Support

For technical issues or questions about the website:
1. Check this README
2. Review browser console for errors
3. Verify all file paths are correct
4. Test in different browsers

---

Built with care for TouchForm AI 🤖
