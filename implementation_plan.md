# ARYAN PUBLIC SCHOOL Website Implementation Plan

## Goal Description
Create a modern, professional, responsive, and visually attractive school profile website for ARYAN PUBLIC SCHOOL. The website will have a premium look with smooth animations, clean UI, professional typography, and responsive design for all devices. It will be built using Next.js, Tailwind CSS, and Framer Motion.

## User Review Required
> [!IMPORTANT]
> Since we are starting from scratch, I plan to initialize a new Next.js project with Tailwind CSS. Please confirm if this is acceptable, or if you already have an existing project setup you would like me to use.
> 
> Also, I will use placeholder images (which I can generate using AI or provide colored placeholders) for the logo, background slideshow, event collages, facility images, and leader portraits. Once the structure is built, you can easily replace them with actual school assets. Is this acceptable?

## Open Questions
1. Do you have a specific color palette in mind (e.g., specific shades of blue/gold/maroon) or should I select an elegant educational palette?
2. Are there specific quotes you want for the daily motivational thought slider, or should I populate it with some standard educational/motivational quotes?
3. For the "Admission Form" button, where should it link to? Should it be a separate page or a downloadable PDF?

## Proposed Changes

We will create a new Next.js application using `npx create-next-app`.

### Setup & Infrastructure
- Initialize Next.js with App Router, TypeScript, and Tailwind CSS.
- Install `framer-motion` for smooth animations.
- Install `lucide-react` or `react-icons` for iconography.
- Set up a custom color palette in `tailwind.config.ts`.

### Components (to be created under `src/components/`)
- `PopupModal`: The initial fullscreen modal showing achievements/announcements.
- `Header`: The top section containing logo, registration details, and the daily quote slider.
- `NavBar`: Sticky navigation bar with smooth scrolling links and mobile hamburger menu.
- `IntroSection`: Hero section with background slideshow and overlay.
- `MissionVision`: Split-panel layout with vertical divider.
- `Motivation`: Leadership messages with side-by-side photo/text layout.
- `Facilities`: Grid of facility cards with hover animations.
- `StudentLife`: Event showcases with a responsive image collage and lightbox for fullscreen viewing.
- `Gallery`: Category-based image lists with a "View More" expansion feature.
- `Footer`: Contact details and social media links.
- `Lightbox`: Reusable image lightbox for Student Life and Gallery sections.

### Pages
- `src/app/page.tsx`: The main landing page assembling all the sections described above.
- `src/app/layout.tsx`: Global layout containing SEO metadata, custom fonts (e.g., Inter or Roboto), and base styles.

## Verification Plan

### Automated Tests
- Run `npm run build` to ensure the Next.js application builds without errors.

### Manual Verification
- Start the development server (`npm run dev`) and test the website in a simulated browser.
- Verify that the initial modal appears correctly.
- Verify smooth scrolling for the navigation bar.
- Test responsive behavior across desktop and mobile layouts.
- Test the Framer Motion animations on scroll and hover.
- Verify that the image lightboxes work correctly.
