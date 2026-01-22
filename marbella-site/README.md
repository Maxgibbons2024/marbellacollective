# Marbella Collective — Website

A complete, production-ready website for Marbella Collective.

## What's Included

```
marbella-site/
├── index.html              # Homepage
├── villa-siza.html         # Villa detail page (template)
├── for-owners.html         # For Owners page with submission form
├── contact.html            # Contact page
├── privacy.html            # Privacy policy
├── terms.html              # Terms of use
├── css/
│   └── styles.css         # Complete design system
└── images/                 # (Placeholder - add your photography here)
```

## Design System

**Typography:**
- Crimson Pro (serif) for headings and titles
- Inter (sans-serif) for body text and UI

**Color Palette:**
- Primary: #FAFAF8 (linen white)
- Text: #2A2A2A (charcoal)
- Accents: #C4A582 (terracotta), #D4A574 (ochre)

**Spacing:**
- Section breaks: 120px
- Element spacing: 60px
- Related items: 30px

## Next Steps

### 1. Replace Phone Numbers & Email
Currently using placeholders: `+34XXXXXXXXX` and `contact@marbellacollective.com`

Find and replace across all HTML files:
- Search: `+34XXXXXXXXX`
- Replace with: Your actual phone number

- Search: `contact@marbellacollective.com`
- Replace with: Your actual email (or keep if correct)

### 2. Add Photography
Place villa images in the `/images` folder, then update image placeholders:

```html
<!-- Current placeholder: -->
<div class="villa-image-placeholder">Villa Name</div>

<!-- Replace with: -->
<img src="images/villa-siza-hero.jpg" alt="Villa Siza" class="villa-image">
```

### 3. Connect Forms
Forms currently have placeholder JavaScript. Connect to a form service:

**Recommended services:**
- **Formspree** (easiest): https://formspree.io
- **Netlify Forms** (if hosting on Netlify)
- **Web3Forms**: https://web3forms.com
- **Custom backend**: Connect to your own API

Example for Formspree:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### 4. Create Remaining Villa Pages
You have one villa template (`villa-siza.html`). Duplicate for remaining 5 villas:

```bash
cp villa-siza.html casa-terracotta.html
cp villa-siza.html villa-limestone.html
cp villa-siza.html casa-blanca.html
cp villa-siza.html villa-oak.html
cp villa-siza.html casa-minimal.html
```

Then update each with:
- Villa-specific title, metadata, description
- Villa-specific images
- Update internal links in homepage

### 5. Legal Review
The privacy policy and terms are minimal templates. Have them reviewed by a lawyer for:
- GDPR compliance (EU/Spain)
- Local jurisdiction requirements
- Business structure specifics

## Deployment Options

### Option 1: Netlify (Recommended)
1. Create free account at netlify.com
2. Drag the `marbella-site` folder onto Netlify
3. Configure custom domain
4. Enable Netlify Forms (automatic form handling)

### Option 2: Vercel
1. Create account at vercel.com
2. Import project
3. Deploy with one click
4. Configure domain

### Option 3: Traditional Hosting
Upload files via FTP to any web host:
- SiteGround, Bluehost, etc.
- Upload entire folder to `public_html`
- Configure domain DNS

### Option 4: GitHub Pages
1. Create GitHub repository
2. Push files to repo
3. Enable GitHub Pages in settings
4. Custom domain configuration

## Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile Safari/Chrome: Latest versions

## Performance Notes

- All pages are under 100KB (excluding images)
- Google Fonts load with preconnect
- CSS animations use GPU acceleration
- No JavaScript dependencies except form handling

## Content Management

To update content:
- Homepage copy: Edit `index.html`
- For Owners: Edit `for-owners.html`
- Villa details: Edit individual villa HTML files
- Global styles: Edit `css/styles.css`

No CMS required unless you want one. Consider:
- **Decap CMS** (formerly Netlify CMS) for Git-based editing
- **Forestry.io** for visual editing
- **CloudCannon** for client-friendly interface

## WhatsApp Integration

Update WhatsApp links with your number:
```html
<a href="https://wa.me/34XXXXXXXXX">WhatsApp</a>
```

Format: Country code + number (no spaces, dashes, or +)
Example: `https://wa.me/34612345678`

Pre-filled messages:
```html
<a href="https://wa.me/34XXXXXXXXX?text=I'm interested in Villa Siza">WhatsApp</a>
```

## SEO Checklist

Before launch:
- [ ] Update meta descriptions (already included)
- [ ] Add Google Analytics (if desired)
- [ ] Submit sitemap to Google Search Console
- [ ] Set up Google Business Profile
- [ ] Add structured data for properties (optional)

## Photography Guidelines

When commissioning or selecting images:
- Natural light only
- Architectural perspective (not real estate photography)
- 3:4 aspect ratio for villa cards
- 16:9 for hero images
- WebP format for performance (with JPG fallback)
- Max 200KB per image after compression

Recommended tools:
- **TinyPNG** for compression
- **Squoosh** for format conversion
- **ImageOptim** (Mac) for batch processing

## Maintenance

Site requires minimal maintenance:
- No database
- No plugins to update
- No security vulnerabilities from CMS
- Static files = fast and secure

Update content by editing HTML files directly or via CMS if added.

## Support

For technical questions about the code structure:
- All CSS is in `css/styles.css` with comments
- HTML follows semantic structure
- Forms use standard HTML5 validation
- Responsive breakpoints: 768px, 1024px

## What's NOT Included

Deliberately omitted (can be added later if needed):
- Blog/journal functionality
- Search functionality
- Filtering/sorting
- User accounts
- Booking system integration
- Live chat widget
- Analytics tracking (add manually)
- Cookie consent banner (add if needed for GDPR)

## Final Notes

This is a complete, production-ready website. It embodies the principles established in the design brief:

- Restraint over abundance
- Architecture over lifestyle
- Privacy as standard
- Selective by design

Every element earns its place. Don't add more unless absolutely necessary.

Good luck with launch.
