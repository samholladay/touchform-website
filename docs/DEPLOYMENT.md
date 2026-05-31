# Deployment Guide - TouchForm AI Website

This guide covers various deployment options for the TouchForm AI website.

## Quick Deployment Options

### 1. GitHub Pages (Free)

**Steps:**
1. Create a new GitHub repository
2. Push your code:
   ```bash
   cd ~/software_trees/touchform_site
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/touchform-ai.git
   git push -u origin main
   ```
3. Go to repository Settings > Pages
4. Select branch: `main`, folder: `/ (root)`
5. Click Save
6. Your site will be live at: `https://yourusername.github.io/touchform-ai`

**Custom Domain:**
- Add a `CNAME` file with your domain name
- Configure DNS with your domain provider
- Add domain in GitHub Pages settings

### 2. Netlify (Free)

**Option A: Drag & Drop**
1. Go to [netlify.com](https://www.netlify.com)
2. Sign up or log in
3. Drag the `touchform_site` folder to the upload area
4. Site is live instantly!

**Option B: Git Integration**
1. Push code to GitHub/GitLab/Bitbucket
2. Connect repository in Netlify
3. Configure build settings (none needed for static site)
4. Deploy automatically on every push

**Custom Domain:**
- Go to Domain Settings in Netlify
- Add your custom domain
- Follow DNS configuration instructions

### 3. Vercel (Free)

**Steps:**
1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub
3. Import your repository
4. Deploy with default settings
5. Site is live!

**Custom Domain:**
- Go to Project Settings > Domains
- Add your domain
- Configure DNS records

### 4. Traditional Web Hosting

**Requirements:**
- Web hosting account (shared hosting, VPS, etc.)
- FTP/SFTP access
- Domain name (optional)

**Steps:**
1. Connect via FTP/SFTP using FileZilla or similar
2. Upload all files to `public_html` or `www` directory
3. Maintain directory structure
4. Access via your domain or hosting URL

**Popular Hosting Providers:**
- Bluehost
- HostGator
- SiteGround
- DreamHost
- DigitalOcean (VPS)

## Domain Configuration

### DNS Settings

For most deployments, you'll need to configure DNS:

**A Record (for root domain):**
```
Type: A
Name: @
Value: [Your hosting IP address]
TTL: 3600
```

**CNAME Record (for www subdomain):**
```
Type: CNAME
Name: www
Value: [Your main domain or hosting URL]
TTL: 3600
```

### SSL/HTTPS

Most modern hosting providers offer free SSL certificates:
- **GitHub Pages**: Automatic with custom domains
- **Netlify**: Automatic with Let's Encrypt
- **Vercel**: Automatic with Let's Encrypt
- **Traditional Hosting**: Usually available through cPanel or control panel

## Pre-Deployment Checklist

Before deploying, ensure:

- [ ] All links are working
- [ ] Email address is correct (info@touchform.ai)
- [ ] Images are optimized
- [ ] Meta tags are updated with correct URLs
- [ ] Favicon files are present
- [ ] robots.txt is configured
- [ ] Test on multiple browsers
- [ ] Test on mobile devices
- [ ] Check page load speed
- [ ] Verify responsive design

## Post-Deployment Tasks

After deployment:

1. **Test the live site**
   - Check all pages load correctly
   - Verify all links work
   - Test contact email button
   - Check mobile responsiveness

2. **Set up analytics** (optional)
   - Google Analytics
   - Plausible Analytics
   - Fathom Analytics

3. **Submit to search engines**
   - Google Search Console
   - Bing Webmaster Tools

4. **Create sitemap** (optional)
   - Generate sitemap.xml
   - Submit to search engines

5. **Monitor performance**
   - Use Google PageSpeed Insights
   - Check Core Web Vitals
   - Monitor uptime

## Updating the Site

### For Git-based deployments (GitHub Pages, Netlify, Vercel):
```bash
# Make your changes
git add .
git commit -m "Update content"
git push
# Site updates automatically
```

### For FTP deployments:
1. Make changes locally
2. Upload modified files via FTP
3. Clear browser cache to see changes

## Troubleshooting

### Site Not Loading
- Check DNS propagation (can take 24-48 hours)
- Verify all files uploaded correctly
- Check hosting account is active

### Styles Not Applying
- Clear browser cache
- Check CSS file paths
- Verify files uploaded to correct directory

### Images Not Showing
- Check image file paths
- Ensure images uploaded to media/ directory
- Verify image file names match HTML references

### Email Link Not Working
- Verify email address is correct
- Check mailto: link format
- Test in different browsers

## Security Best Practices

1. **Use HTTPS** - Always enable SSL/TLS
2. **Keep backups** - Regular backups of all files
3. **Update regularly** - Keep hosting software updated
4. **Monitor access** - Check server logs periodically
5. **Use strong passwords** - For hosting accounts

## Performance Optimization

1. **Compress images** - Use tools like TinyPNG
2. **Minify CSS/JS** - Use online minifiers (optional)
3. **Enable caching** - Configure via .htaccess or hosting settings
4. **Use CDN** - Consider Cloudflare for global distribution
5. **Optimize fonts** - Limit font weights and styles

## Support Resources

- **GitHub Pages**: [docs.github.com/pages](https://docs.github.com/pages)
- **Netlify**: [docs.netlify.com](https://docs.netlify.com)
- **Vercel**: [vercel.com/docs](https://vercel.com/docs)

---

Need help? Contact your hosting provider's support team or consult their documentation.
