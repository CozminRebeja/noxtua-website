# Noxtua Website Recreation Guide - Next.js

## Overview

This document provides a comprehensive breakdown of the Noxtua website (https://www.noxtua.com/) to facilitate its recreation in Next.js with React components.

## Design System

### Color Palette

- **Primary Background**: Deep navy/dark blue (#0A0E27 or similar)
- **Accent Color**: Bright cyan/blue (#00D4FF or similar) - used for CTAs and highlights
- **Text Primary**: White (#FFFFFF)
- **Text Secondary**: Light gray/blue tint
- **Card Backgrounds**: Semi-transparent dark with subtle gradients

### Typography

- **Headings**: Large, bold, modern sans-serif (likely Inter, Poppins, or similar)
- **Body Text**: Clean sans-serif, good readability
- **Hierarchy**: Clear distinction between H1, H2, H3 with significant size differences

### Visual Style

- Modern, professional, tech-forward aesthetic
- Dark theme throughout
- Glassmorphism effects on cards
- Smooth animations and transitions
- High-quality photography (team, office scenes)
- Badge/certification icons

## Website Structure

### Navigation

**Header Components:**

- Logo (Noxtua branding with icon)
- Navigation menu items
- Language selector (likely DE/EN)
- CTA button (likely "Get Started" or "Contact")
- Sticky/fixed header on scroll

### Page Sections (Top to Bottom)

#### 1. Hero Section

**Content:**

- Main headline: "Meet the secure Legal AI for legal"
- Subheading/description
- Primary CTA button
- Secondary CTA or link
- Hero image or animated element

**Key Features:**

- Full viewport height
- Centered content
- Strong visual hierarchy
- Eye-catching animation on load

#### 2. Selected Clients Section

**Content:**

- "Selected Clients" heading
- Logo grid/carousel of client companies
- Logos should be monochrome/white for consistency

**Layout:**

- Horizontal scrolling or grid layout
- 4-6 logos visible at once
- Subtle hover effects

#### 3. Testimonials Carousel

**Content:**

- Multiple testimonial cards with:
  - Quote text (in original language - German/English)
  - Author name
  - Author title/position
  - Company name
  - Author photo
  - Company logo

**Testimonials to Include:**

1. Philipp Lohmann and Benedikt Coridaß - Head of Derivatives Legal
   - German quote about precision, source connectivity, data security
2. Claudia Herger - Inhouse Legal Counsel Würth-Gruppe

   - English quote about legal design tasks efficiency

3. Dr. Stanislaus Jaworski - Partner at NORDEMANN

   - English quote: "Noxtua delivers what others promise..."

4. Dr. Bernd-Michael Zinow - General Counsel, EnBW

   - English quote: "Most specialized Legal AI..."

5. Dr. Markus Kaulartz - Partner at CMS, Co-Initiator
   - English quote about legal competency + compliance

**Design:**

- Carousel/slider component
- Auto-play with manual controls
- Card-based layout with background images
- Smooth transitions

#### 4. Certified Security Section

**Content:**

- "Certified Security" heading
- Security badge/certification icons
- Trust indicators

#### 5. Europe's Sovereign Legal AI Section

**Three Feature Cards:**

**Card 1: Legally Compliant**

- Icon/illustration
- Heading: "Legally Compliant"
- Description: "GDPR-compliant, hosted on a sovereign European cloud, and fulfilling professional confidentiality requirements (Section 43e German Federal Code for Lawyers, Section 203 German Criminal Code)."

**Card 2: Made in Europe**

- Icon/illustration
- Heading: "Made in Europe"
- Description: "Originated from research at Oxford University and Imperial College London. Built in Berlin with a strong commitment to European values such as privacy, transparency, and rule of law."

**Card 3: Legally Competent**

- Icon/illustration
- Heading: "Legally Competent"
- Description: "An intuitive chat interface based on proprietary AI models trained on exclusive high-quality legal data. Highly specialized in the precise use of legal language and accurate performance of legal tasks, minimizing the risk of hallucinations."
- Sub-note: "Beck-Noxtua trained with exclusive legal data by Germany's leading legal publisher C.H.Beck and their database beck-online, the largest in the German-speaking world."
- Beck logo image

**Layout:**

- Three-column grid (responsive to single column on mobile)
- Icon at top of each card
- Glassmorphic card design
- Hover effects

#### 6. Features Section - "Welcome to the future of Legal AI"

**Header:**

- "Analyze, draft, research" subheading
- "Welcome to the future of Legal AI" main heading

**Four Feature Tabs/Cards:**

**Tab 1: Legal Research**

- Title: "Legal Research"
- Description: "Research legal issues and search for legal texts with ease. Our solution "thinks like a lawyer" and answers your legal research queries by taking context into account, providing sources and references with ease."
- Accompanying image/screenshot

**Tab 2: Document Review**

- Title: "Document Review"
- Description: "Review and analyze legal documents in moments. Noxtua is tailored to your needs as a lawyer and helps you gain insight. Use Noxtua to answer your questions about legal documents and use the results to draft letters or emails."
- Accompanying image/screenshot

**Tab 3: Document Drafting**

- Title: "Document Drafting"
- Description: "Gain a comprehensive understanding of your legal documents with AI-powered summaries and draft individual paragraphs and entire legal texts such as contracts while easily switching between different languages."
- Accompanying image/screenshot

**Tab 4: Matrix Analysis**

- Title: "Matrix Analysis"
- Description: "Turn document collections into actionable insights with Matrix Analysis. Extract critical information and identify discrepancies instantly via this organized grid format. Transform your legal work by enabling faster analysis and more confident decision-making."
- Accompanying image/screenshot

**Design:**

- Tab-based interface or scrolling cards
- Large product screenshots/mockups
- Left-right alternating layout (image/text)
- Smooth transitions between tabs

#### 7. News/Announcement Section

**Content:**

- Badge: "NEWS"
- Headline: "Noxtua raises € 80.7 Million for Europe's sovereign Legal AI"
- Logo: Noxtua logo
- Investor logos grid
- Subheading: "Strategic combination of AI, legal, and computing expertise"
- Description: "Series B with renowned investors: C.H.Beck (Germany's leading legal publisher), Northern Data (leading AI and High-Performance Computing solutions company), business law firm CMS as co-initiator of Noxtua, and the international law firm Dentons."
- Additional note: "Soon available: integrated Legal AI Workspace 'Beck-Noxtua' with C.H.Beck's exclusive data."
- Tagline: "Welcome to the future of Legal AI"

**Design:**

- Prominent section with strong visual treatment
- Centered layout
- Investor logo showcase

#### 8. "Noxtua is for..." Section

**Two Target Audience Cards:**

**Card 1: Law Firms**

- Background image (law firm setting)
- Heading: "Law Firms"
- Description: "Noxtua empowers you with its intuitive interface to tackle demanding projects in your law firm and efficiently finish routine tasks, freeing up valuable time for counseling and consultation. By leveraging Europe's sovereign Legal AI, you can streamline your workflow without compromising on the quality of your legal services or the security of your clients' personal data. Transform your work with trust and stay ahead of the curve in today's competitive legal environment."

**Card 2: Legal Departments**

- Background image (corporate setting)
- Heading: "Legal Departments"
- Description: "Noxtua empowers you as a corporate lawyer to face an array of complex challenges in today's fast-paced legal landscape. Europe's leading sovereign Legal AI offers you with its intuitive interface the tools to efficiently handle tedious routine tasks and also tackle complex legal problems with speed and precision without sacrificing quality or security. Transform your legal work with trust and experience the future of sovereign Legal AI."

**Design:**

- Two-column layout (stacks on mobile)
- Image overlays with text
- CTAs on each card
- Hover effects revealing more info

#### 9. Awards Section

**Content:**

- "Awards" heading
- Grid of award badges/logos
- Timeline or gallery format

#### 10. Press/Featured In Section

**Content:**

- "As Featured in" heading
- Media outlet logos (newspapers, tech publications, legal journals)
- Monochrome/grayscale treatment

**Layout:**

- Horizontal scrolling or grid
- Equal sizing for all logos

#### 11. Newsletter Signup Section

**Content:**

- Heading: "Subscribe to our newsletter for updates"
- Email input field
- Submit button
- Background imagery or pattern

**Design:**

- Full-width section
- Centered content
- Visual interest (gradient, pattern, or image)

### Footer

**Content Columns:**

- **Solutions**: Links to product features
- **Company**: About, Team, Careers, etc.
- **News**: Blog, Press, Media Kit
- **Contact**: Email, Social media links
- **Locations**: Berlin • Paris • Zagreb
- Legal links (Privacy Policy, Terms, Imprint)
- Social media icons
- Copyright notice

**Design:**

- Multi-column layout
- Dark background (slightly lighter than body)
- Organized link sections
- Bottom bar with copyright and locations

## Technical Implementation Notes

### Next.js Structure

```
/app
  /page.jsx (Home page)
  /layout.jsx (Root layout with header/footer)
  /components
    /Header.jsx
    /Hero.jsx
    /ClientsSection.jsx
    /TestimonialsCarousel.jsx
    /SecuritySection.jsx
    /FeaturesSection.jsx
    /NewsSection.jsx
    /TargetAudienceCards.jsx
    /AwardsSection.jsx
    /PressSection.jsx
    /Newsletter.jsx
    /Footer.jsx
  /styles
    /globals.css
  /public
    /images
    /logos
```

### Key Libraries/Dependencies

- **Next.js 14+** with App Router
- **Tailwind CSS** for styling
- **Framer Motion** for animations
- **Swiper** or **Embla Carousel** for carousels
- **React Icons** for icon components
- **next/image** for optimized images

### Animation Recommendations

- Fade-in animations on scroll (Intersection Observer)
- Smooth scroll behavior
- Parallax effects on hero section
- Card hover animations (subtle lift, glow)
- Carousel smooth transitions
- Button hover states with color shifts
- Loading animations for images

### Responsive Breakpoints

- Mobile: 320px - 767px
- Tablet: 768px - 1023px
- Desktop: 1024px - 1439px
- Large Desktop: 1440px+

### Performance Optimizations

- Lazy load images below the fold
- Use Next.js Image component with appropriate sizes
- Code split components
- Preload critical fonts
- Minimize layout shift
- Use blur placeholders for images

### Accessibility Considerations

- Semantic HTML elements
- ARIA labels for interactive elements
- Keyboard navigation support
- Focus visible states
- Alt text for all images
- Sufficient color contrast
- Skip to main content link

## Content Guidelines

- Maintain bilingual support (English/German)
- Professional, authoritative tone
- Focus on security, compliance, and European sovereignty
- Emphasize AI specialization for legal work
- Highlight client testimonials and trust indicators
- Clear CTAs throughout the journey

## Interactive Elements

- Sticky navigation with scroll detection
- Testimonial carousel with auto-play and manual controls
- Tab-based feature showcase
- Hover effects on all cards and buttons
- Newsletter form with validation
- Smooth scroll to section anchors
- Mobile menu (hamburger)

## Key Messaging Points

1. Europe's sovereign Legal AI
2. GDPR compliance and data security
3. Specialized for legal professionals
4. Trained on exclusive high-quality legal data
5. Intuitive interface
6. Made in Europe (Berlin-based)
7. Backed by leading legal and tech investors
8. Minimized hallucination risk
9. Professional confidentiality compliant
10. Multi-language support

## Design Pattern Inspiration

The website follows modern SaaS landing page patterns with:

- Dark theme aesthetic (trending in tech/AI products)
- Glassmorphism UI elements
- Large hero sections
- Social proof (clients, testimonials, awards)
- Feature showcases with visuals
- Trust indicators (security badges, locations, investors)
- Clear CTAs throughout
- Newsletter capture

## Next Steps for Development

1. Set up Next.js project with TypeScript
2. Configure Tailwind CSS with custom color palette
3. Implement component structure
4. Source or create placeholder images
5. Build reusable UI components (Button, Card, Section)
6. Implement animations with Framer Motion
7. Add carousel functionality
8. Set up form handling for newsletter
9. Implement responsive design
10. Add i18n for multi-language support
11. Optimize performance and accessibility
12. Test across devices and browsers
