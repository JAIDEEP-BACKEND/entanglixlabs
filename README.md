# Entanglix Labs - Official Website

A modern, production-ready website for Entanglix Labs, showcasing innovative IoT products and solutions. Built with React, TypeScript, and Tailwind CSS for optimal performance and user experience.

## Features

- **Modern Design**: Minimal, futuristic aesthetic with blue-to-white gradients and smooth animations
- **Fully Responsive**: Mobile-first design that works seamlessly across all devices
- **Smooth Navigation**: One-click smooth scrolling between sections
- **Interactive Shop**: Featured VFT Server product with complete checkout flow
- **SEO Optimized**: Comprehensive meta tags for search engines and social media
- **Accessibility**: Semantic HTML, ARIA labels, and keyboard navigation support
- **Performance**: Code splitting, lazy loading, and optimized build for fast loading

## Tech Stack

- **Framework**: React 18 with TypeScript
- **Styling**: Tailwind CSS with custom gradient configurations
- **Icons**: Lucide React for consistent, scalable icons
- **Build Tool**: Vite for lightning-fast development and optimized builds
- **Linting**: ESLint with TypeScript support

## Quick Start

### Prerequisites

- Node.js 16+ and npm installed on your system

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd entanglix-labs
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The website will be available at `http://localhost:5173`

## Available Scripts

- `npm run dev` - Start development server with hot module replacement
- `npm run build` - Build for production (outputs to `dist/` directory)
- `npm run preview` - Preview production build locally
- `npm run lint` - Run ESLint to check code quality
- `npm run typecheck` - Run TypeScript type checking

## Project Structure

```
entanglix-labs/
├── src/
│   ├── components/        # React components
│   │   ├── Navigation.tsx    # Header with navigation
│   │   ├── Hero.tsx          # Hero section with CTA
│   │   ├── About.tsx         # About, founders, and patents
│   │   ├── Shop.tsx          # Featured product section
│   │   ├── CheckoutModal.tsx # Checkout flow component
│   │   ├── Certifications.tsx # Awards and certifications
│   │   └── Footer.tsx        # Footer with contact info
│   ├── config/           # Configuration files
│   │   └── theme.ts         # Theme and color configuration
│   ├── data/             # Content and data
│   │   └── content.ts       # All website content
│   ├── types/            # TypeScript type definitions
│   │   └── index.ts         # Interface definitions
│   ├── App.tsx           # Main app component
│   ├── main.tsx          # Application entry point
│   └── index.css         # Global styles and animations
├── public/               # Static assets
├── index.html            # HTML template with SEO meta tags
└── package.json          # Dependencies and scripts
```

## Sections Overview

### 1. Hero Section
- Compelling headline and value proposition
- Smooth scroll CTA to About section
- Animated entrance effects
- Gradient background with radial overlays

### 2. About Section
- Company mission and vision
- Founder profiles (Jaideep Taak & Ipshita Bhardwaj)
- Six patent/innovation cards
- Interactive hover effects

### 3. Shop Section
- Featured VFT Server product (₹1500)
- Detailed product description
- 10 key features with icons
- Functional "Buy Now" button
- Integrated checkout modal

### 4. Certifications Section
- Six certification/award cards
- Grid layout with hover animations
- Placeholder areas for certificate images
- Professional presentation

### 5. Footer
- Contact information
- Social media links (LinkedIn, GitHub, Instagram)
- Location details
- Copyright information

## Checkout Flow

The website includes a complete mock checkout system:

1. Click "Buy Now" on the VFT Server product
2. Fill out shipping information form
3. Submit order (simulated processing)
4. Receive confirmation message

**Note**: This is a demonstration checkout. For production, integrate with payment providers:
- **India**: Razorpay, PayU, Instamojo
- **Global**: Stripe, PayPal

## Image Placeholders

The website is designed to accept product and certification images. Recommended specifications:

- **Product Images**: 1200x1200px, PNG/JPG, square aspect ratio
- **Certification Images**: 1920x1080px, PNG/JPG, landscape 16:9
- **Founder Photos**: 400x400px, PNG/JPG, square with rounded corners
- **Social Media Preview**: 1200x630px for Open Graph tags

## Customization

### Updating Content

Edit `src/data/content.ts` to modify:
- Founder information
- Patent/innovation details
- Product specifications
- Certification lists

### Theme Customization

Edit `src/config/theme.ts` to adjust:
- Color schemes
- Gradient configurations
- Spacing values
- Animation properties

### Adding New Sections

1. Create component in `src/components/`
2. Import in `src/App.tsx`
3. Add navigation link in `src/components/Navigation.tsx`
4. Update content in `src/data/content.ts` if needed

## Deployment

### Static Hosting (Recommended)

The website is built as a static site and can be deployed to:

- **Netlify**:
  ```bash
  npm run build
  # Deploy dist/ folder via Netlify dashboard or CLI
  ```

- **Vercel**:
  ```bash
  npm run build
  # Deploy dist/ folder via Vercel dashboard or CLI
  ```

- **GitHub Pages**:
  ```bash
  npm run build
  # Deploy dist/ folder to gh-pages branch
  ```

- **AWS S3 + CloudFront**:
  ```bash
  npm run build
  # Upload dist/ folder to S3 bucket
  # Configure CloudFront distribution
  ```

### Build Configuration

The production build is optimized with:
- Code splitting for faster initial load
- Minified CSS and JavaScript
- Optimized assets with compression
- Source maps for debugging

## Performance Optimization

- **Lazy Loading**: Components and routes load on demand
- **Code Splitting**: Automatic chunking for optimal caching
- **Image Optimization**: WebP format recommended for images
- **CSS Purging**: Unused Tailwind classes removed in production
- **Gzip Compression**: Enabled for text-based assets

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## SEO Features

- Semantic HTML structure
- Comprehensive meta tags
- Open Graph protocol for social sharing
- Twitter Card support
- Structured data ready
- Fast page load times
- Mobile-friendly design

## Accessibility

- ARIA labels on interactive elements
- Keyboard navigation support
- Sufficient color contrast ratios
- Screen reader friendly
- Focus indicators on all interactive elements
- Semantic HTML for better structure

## UX Design Decisions

1. **Blue Gradient Theme**: Represents technology, trust, and innovation
2. **Smooth Scrolling**: Creates seamless navigation experience
3. **Hover Animations**: Provides visual feedback and engagement
4. **Mobile-First**: Ensures accessibility on all devices
5. **Clear CTAs**: Strategic placement of action buttons
6. **Generous Spacing**: Reduces cognitive load and improves readability
7. **Consistent Icons**: Lucide React library for unified visual language
8. **Shadow Effects**: Adds depth and hierarchy to cards

## Future Enhancements

- Blog section for company updates
- Multi-language support
- Product comparison tool
- Customer testimonials section
- Live chat integration
- Newsletter subscription
- Advanced filtering for product catalog
- Real payment gateway integration

## Support

For questions or support:
- Email: contact@entanglixlabs.com
- Location: Chandigarh, India

## License

© 2025 Entanglix Labs. All rights reserved.

---

Built with care for a smarter, more connected future.
