# Wexham Road Dental Surgery Website

A premium, production-ready dental surgery website built for client sales. Designed to impress and convert.

## Live Preview

| | Link |
|---|---|
| **Live Site** | [Add your Netlify URL here](https://your-site.netlify.app) |
| **Local** | http://localhost:3000 |

## Pages

| Page | Description |
|---|---|
| `index.html` | Main landing page — hero, services, team, testimonials, booking form |
| `pricing.html` | Full NHS & private pricing, finance options, FAQs |

## Features

- Luxury teal + gold design system
- Custom animated cursor
- Scroll-triggered reveal animations
- Filterable service cards
- Mobile responsive with hamburger menu
- Booking form with validation
- Animated ticker bar
- Before/after pricing comparison

## Tech Stack

- Pure HTML / CSS / JavaScript — zero frameworks
- Google Fonts: Fraunces + Plus Jakarta Sans
- IntersectionObserver for scroll animations
- CSS custom properties for theming

## Performance

- WebP images via Unsplash CDN
- Async font loading (non-render-blocking)
- Hero image preloaded
- Netlify cache headers configured
- No JS frameworks — instant first paint

## Deployment

### Netlify (Recommended)

1. Push to GitHub
2. Connect repo on Netlify
3. Build command: *(leave empty)*
4. Publish directory: `/`
5. Deploy

### Local Development

```bash
python -m http.server 3000
```

Then open [http://localhost:3000](http://localhost:3000)

## Customisation

To adapt for a real client, update:

- Business name, address, phone, email in `index.html` and `pricing.html`
- Team names, roles and photos
- NHS prices (set by government, update annually)
- Private prices to match the practice
- Google Maps embed in contact section
- Hero and team images with real photos

## License

Built for client resale. All rights reserved.
