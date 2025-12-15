# Cove Marketing Site

Enterprise-grade marketing website for Cove — a unified inbox platform for business communication.

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **Components:** shadcn/ui (customized)
- **Icons:** Lucide React
- **Typography:** Inter font family
- **Theme:** Light/Dark mode with system preference detection

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

## Project Structure

```
src/
├── app/
│   ├── layout.tsx      # Root layout with metadata & theme
│   ├── page.tsx        # Main landing page
│   └── globals.css     # Global styles & CSS variables
├── components/
│   ├── ui/             # shadcn/ui components
│   ├── sections/       # Page sections
│   │   ├── hero.tsx
│   │   ├── social-proof.tsx
│   │   ├── problem-solution.tsx
│   │   ├── capabilities.tsx
│   │   ├── product-showcase.tsx
│   │   ├── security.tsx
│   │   ├── integrations.tsx
│   │   ├── pricing.tsx
│   │   └── final-cta.tsx
│   ├── navigation.tsx
│   ├── footer.tsx
│   ├── product-mockup.tsx
│   └── theme-provider.tsx
└── lib/
    └── utils.ts
```

## Design System

### Colors

| Role | Light | Dark |
|------|-------|------|
| Background | #FFFFFF | #0F0F10 |
| Surface | #F7F7F8 | #1A1A1C |
| Primary | #0066FF | #3B82F6 |
| SMS Channel | #3B82F6 | #3B82F6 |
| Email Channel | #F59E0B | #F59E0B |
| WhatsApp Channel | #22C55E | #22C55E |

### Typography

- **Headings:** Geist Sans, semi-bold/bold, tight tracking
- **Body:** Geist Sans, regular, 16-18px base

## Deployment

Deploy to Vercel or Netlify:

```bash
# Build
npm run build

# The output will be in .next/ directory
```

## Performance Targets

- Lighthouse: 95+ all categories
- LCP < 2.5s
- No layout shift
- Total JS < 100KB

---

© 2025 Cove · Melbourne, Australia
