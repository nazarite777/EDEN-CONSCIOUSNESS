# EDEN Consciousness - Holding Company Website

![EDEN Consciousness](https://img.shields.io/badge/EDEN-Consciousness-2c5f2d?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-4a9c4c?style=for-the-badge)
![License](https://img.shields.io/badge/License-Proprietary-d4af37?style=for-the-badge)

## Overview

EDEN Consciousness is a dynamic holding company website that unites three distinct businesses under one umbrella:

- **Hands Detail Shop** - Premium Auto Detailing & Care
- **Eden Publishing House** - Bringing Stories & Ideas to Life
- **Spiritual Development Temple** - Nurturing Mind, Body & Spirit

This website serves as the central hub to promote and drive traffic to all three business entities.

## Features

### Core Features
- Modern, responsive single-page design
- Smooth scroll navigation
- Mobile-friendly interface with hamburger menu
- SEO optimized for search engines
- Professional business showcase sections
- Contact form for lead generation
- Accessibility features

### Technical Features
- Pure HTML5, CSS3, and JavaScript (no frameworks required)
- CSS Grid and Flexbox for responsive layouts
- Intersection Observer API for scroll animations
- Mobile-first responsive design
- Cross-browser compatible
- Performance optimized
- Print-friendly styles

## File Structure

```
EDEN-CONSCIOUSNESS/
│
├── index.html          # Main HTML file
├── styles.css          # Stylesheet with all styling
├── script.js           # JavaScript for interactivity
└── README.md          # This file
```

## Getting Started

### Requirements
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- No server or build process required

### Installation

1. Clone or download this repository:
```bash
git clone https://github.com/nazarite777/EDEN-CONSCIOUSNESS.git
cd EDEN-CONSCIOUSNESS
```

2. Open the website:
   - Simply open `index.html` in your web browser
   - Or use a local development server:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Using PHP
php -S localhost:8000
```

3. Access the site at `http://localhost:8000`

## Customization Guide

### Colors
The color scheme is defined in CSS variables in `styles.css`:

```css
:root {
    --primary-color: #2c5f2d;      /* Main green */
    --primary-dark: #1a3a1b;        /* Dark green */
    --primary-light: #4a9c4c;       /* Light green */
    --secondary-color: #8b7355;     /* Brown */
    --accent-gold: #d4af37;         /* Gold */
    --accent-purple: #6b4e71;       /* Purple */
}
```

### Content
Edit `index.html` to update:
- Business names and descriptions
- Services offered
- Contact information
- Taglines and messaging

### Styling
Modify `styles.css` to change:
- Layouts and spacing
- Typography and fonts
- Colors and themes
- Animations and transitions

### Functionality
Update `script.js` to add or modify:
- Navigation behavior
- Form handling
- Animations
- Tracking and analytics

## Business Sections

### 1. Hands Detail Shop
Showcases premium automotive detailing services including:
- Premium Hand Wash & Detailing
- Interior Deep Cleaning
- Paint Correction & Protection
- Ceramic Coating Applications
- Headlight Restoration

### 2. Eden Publishing House
Highlights publishing services including:
- Traditional & Hybrid Publishing
- Editorial Services & Ghostwriting
- Book Design & Layout
- Distribution & Marketing
- Author Development Programs

### 3. Spiritual Development Temple
Features spiritual growth services including:
- Spiritual Counseling & Guidance
- Meditation & Mindfulness Programs
- Community Gatherings & Retreats
- Educational Workshops
- Personal Development Coaching

## Contact Information

The website includes contact forms and email addresses for:
- General inquiries: info@edenconsciousness.com
- Detail Shop: detailshop@edenconsciousness.com
- Publishing: publishing@edenconsciousness.com
- Temple: temple@edenconsciousness.com

**Note:** Update these email addresses with your actual business emails.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

The website is optimized for performance:
- Minimal HTTP requests
- Optimized CSS and JavaScript
- No external dependencies (except Google Fonts)
- Fast load times
- Efficient animations using CSS transforms

## SEO Optimization

The site includes:
- Semantic HTML5 markup
- Meta descriptions and keywords
- Proper heading hierarchy
- Alt text for images (when added)
- Mobile-friendly design
- Fast loading speeds

## Future Enhancements

Potential additions:
- [ ] Blog section for content marketing
- [ ] Gallery/portfolio for each business
- [ ] Online booking system for Detail Shop
- [ ] Manuscript submission portal for Publishing
- [ ] Event calendar for Temple
- [ ] Multilingual support
- [ ] Dark mode toggle
- [ ] Customer testimonials
- [ ] Live chat integration
- [ ] Newsletter signup

## Deployment

### Static Hosting Options

Deploy to any static hosting service:

1. **GitHub Pages**
   - Push to GitHub
   - Enable GitHub Pages in repository settings
   - Select branch to deploy

2. **Netlify**
   - Connect repository
   - Deploy automatically on push

3. **Vercel**
   - Import repository
   - Deploy with zero configuration

4. **Traditional Web Hosting**
   - Upload all files via FTP
   - Point domain to hosting

### Domain Setup

1. Purchase a domain (e.g., edenconsciousness.com)
2. Point DNS to your hosting provider
3. Configure SSL certificate (usually automatic)
4. Update contact email addresses in HTML

## Analytics Integration

To add analytics, update `script.js` with your tracking code:

```javascript
// Google Analytics example
gtag('config', 'GA_MEASUREMENT_ID');

// Track events
function trackEvent(category, action, label) {
    gtag('event', action, {
        'event_category': category,
        'event_label': label
    });
}
```

## License

Copyright © 2025 EDEN Consciousness. All rights reserved.

This is proprietary software. Unauthorized copying, distribution, or modification is prohibited.

## Support

For technical support or questions:
- Email: support@edenconsciousness.com
- Website: [Coming Soon]

## Credits

- Design & Development: EDEN Consciousness Team
- Fonts: Google Fonts (Playfair Display, Montserrat)

---

**Built with passion to elevate excellence in service, publishing, and spiritual development.**

🌟 EDEN Consciousness - Transforming Lives, One Business at a Time 🌟
