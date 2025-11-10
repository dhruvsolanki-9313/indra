# INDRA COMPUTERS - Dark 3D Animated Design Guidelines

## Design Approach
**Premium Dark Tech Educational Platform with 3D Immersion**
Drawing inspiration from modern tech platforms with a focus on dark mode aesthetics, 3D particle systems, and glassmorphism throughout the entire website.

## Core Design Philosophy
**Dark Premium Tech-Savvy Educational Experience**
- **Dark theme foundation** - Deep dark backgrounds (near-black #0a0a0a to #1a1a1a) throughout all sections
- 3D animated particle network background spanning entire page
- Floating geometric shapes (cubes, spheres, toruses) with wireframe aesthetics in cyan/blue accents
- Glassmorphism UI with frosted dark glass effects (backdrop-blur with semi-transparent dark backgrounds)
- Smooth parallax scrolling creating depth across all sections
- Interactive 3D card transforms with tilt effects
- Glow effects and neon accents (cyan #06b6d4, blue #3b82f6) against dark backgrounds

## Typography System

**Font Families:**
- Primary: Inter (headings, UI) - weights 600, 700, 800
- Secondary: Plus Jakarta Sans (body) - weights 400, 500, 600

**Hierarchy:**
- Hero Headline: text-6xl lg:text-7xl font-bold
- Section Headers: text-4xl lg:text-5xl font-bold
- Subsection Titles: text-2xl lg:text-3xl font-semibold
- Course Titles: text-xl font-semibold
- Body Text: text-base lg:text-lg
- Small Print: text-sm

**Dark Theme Text Colors:**
- Primary text: white/gray-50
- Secondary text: gray-300/gray-400
- Accent text: cyan-400/blue-400

## Layout & Spacing System

**Tailwind Spacing:** Use units of 4, 6, 8, 12, 16, 20, 24
- Component padding: p-6 to p-8
- Section spacing: py-16 lg:py-24
- Card gaps: gap-6 lg:gap-8
- Container: mx-4 lg:mx-auto max-w-7xl

**Grid System:**
- Course cards: grid-cols-1 md:grid-cols-2 lg:grid-cols-3
- Features: grid-cols-2 lg:grid-cols-4
- Testimonials: grid-cols-1 lg:grid-cols-3

## Page Structure & Dark 3D Theme Application

### Hero Section (Full viewport)
- Dark background with particle network overlay
- 3D floating shapes (cyan/blue wireframes)
- Large hero image with dark gradient overlay
- Glassmorphic content container
- Dual CTAs with glass effect and glow

### Course Categories (9 Cards)
- Academic, Programming, Web Design, MS Office, Kids, Degree, Accounting, Graphic Design, AI/Robotics
- Each card: dark glass background, 3D tilt on hover, course-specific animations (pulse/spin/bounce)
- Cyan/blue accent borders and glows

### Key Selling Points (13 Feature Cards)
- Dark glassmorphic cards with animated counters
- Icons with cyan/blue glow effects
- 3D depth transforms on scroll
- Statistics in prominent glowing text

### Course Details (Accordion)
- Dark glass expandable panels
- Smooth expand/collapse with 3D depth
- Syllabus, certification, fees, schedule per course

### Facilities Showcase
- Image gallery with dark overlay frames
- Dark glass feature list overlay
- 3D virtual tour button with glow

### Testimonials Carousel
- 3 dark glass cards on desktop
- Student photos with subtle glow borders
- Smooth slide animations with parallax

### Contact Section
- Two-column: dark glass form + info panel
- Glowing input fields on focus
- Floating CTA button with pulsing glow

## Component Library

**Navigation:**
- Sticky dark glassmorphic header with backdrop-blur
- Cyan/blue accent on active states
- Mobile: full-screen dark overlay menu

**Buttons:**
- Primary: Dark glass with cyan/blue glow, backdrop-blur
- Secondary: Dark outline with glow on hover
- Floating: Fixed position, pulsing glow, dark glass

**Cards:**
- Dark glassmorphic backgrounds (bg-black/20 with backdrop-blur)
- Cyan/blue accent borders
- 3D tilt transforms on hover
- Glow shadows

**Forms:**
- Dark glass input fields
- Cyan/blue glow on focus
- Floating dark labels

**3D Elements:**
- Particle network: cyan/blue particles with connecting lines across entire page
- Geometric shapes: wireframe cubes/spheres rotating continuously throughout all sections
- Parallax: multi-layer particle movement

## Animations & Dark Theme Effects

**Continuous Animations:**
- Particle drift and connections
- Geometric shape rotation
- Subtle glow pulsing on interactive elements

**Scroll Animations:**
- Parallax particle layers
- Cards fade-up with scale
- Counter animations with glow
- 3D depth reveals

**Hover States:**
- 3D tilt (mouse-reactive)
- Glow intensity increase
- Scale and blur effects
- Cyan/blue accent highlights

## Images

**Hero:** Modern computer lab with dark blue/cyan color grading, gradient overlay
**Facilities:** AC classrooms, workstations - all with dark, modern aesthetic
**Testimonials:** Student photos with subtle cyan border glow

Use Heroicons (outline style) throughout with cyan/blue fills

## Accessibility
- WCAG AA contrast (light text on dark backgrounds)
- Reduced motion support (disable 3D effects)
- Keyboard navigation with visible dark-on-light focus indicators
- ARIA labels for all animated elements

## Responsive Behavior
- Desktop: Full 3D effects, particle system, multi-column
- Tablet: Simplified 3D, 2-column grids, reduced particles
- Mobile: Single column, essential animations only, touch-optimized dark glass elements