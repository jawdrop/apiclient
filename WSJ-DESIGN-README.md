# WSJ-Inspired News Article Design

Modern, responsive news article layout inspired by Wall Street Journal mobile design.

## Files Created

- `wsj-design.html` - Main HTML file with article structure
- `stylesheets/wsj-style.css` - Complete styling with responsive design

## Features

### Design Elements
- **Dark header** with brand navigation and stock tickers
- **Stock ticker bar** showing live market data with color-coded changes
- **Prominent logo** (WSJ-style centered branding)
- **Authentication buttons** (Subscribe & Sign In)
- **Article tags** (Exclusive badge, category tags)
- **Typography hierarchy** with large, readable headlines
- **Author byline** with follow button
- **Action buttons** (Share, text size, comments, audio)
- **Responsive image** handling
- **Bottom navigation** bar with domain display

### Responsive Design
- Mobile-first approach (optimized for 375px+ screens)
- Tablet optimization (768px+)
- Desktop support (1024px+)
- iOS safe area support

### Color Scheme
- Dark header: `#2d2d2d`
- Primary brand color: `#0274b6`
- Success green: `#4caf50`
- Error red: `#f44336`
- Clean white backgrounds with subtle borders

## How to View

1. Open `wsj-design.html` in your web browser
2. View on mobile (375px width) for best experience
3. Test responsive behavior by resizing browser window

## Customization

### Change Brand Name
Edit the logo in HTML:
```html
<h1 class="logo">YOUR BRAND</h1>
```

### Update Colors
Modify CSS variables in `wsj-style.css`:
- Primary color: `.btn-subscribe { background-color: #0274b6; }`
- Header color: `.header { background-color: #2d2d2d; }`

### Add More Articles
Duplicate the `<main class="article">` section with new content.

## Technologies Used
- HTML5 semantic markup
- CSS3 with Flexbox
- SVG icons
- Responsive design patterns
- Mobile-first methodology

## Browser Support
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (iOS 12+)
- Chrome Mobile (latest)

---

Created based on WSJ mobile design patterns for modern news article presentation.
