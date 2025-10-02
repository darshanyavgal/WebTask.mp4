# Modern Portfolio Website

## Overview

This is a modern, responsive portfolio website built with vanilla HTML, CSS, and JavaScript featuring a luminous neo-glass design theme. The project showcases a complete single-page application with fixed header navigation, hero section with stats, features grid with real images, workflow steps with real images, portfolio carousel with real images, and enhanced footer. It uses Swiper.js for the slider and implements smooth scrolling navigation and interactive glow effects on hover. The site features a professional dark gradient theme with frosted glass panels, backdrop blur, animated radial gradients, and cursor-reactive spotlight effects across a mobile-first responsive design.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Single-Page Application (SPA) Design**
- The application uses a traditional multi-section SPA layout without a framework
- Sections include: Fixed Header with Navigation, Hero with Stats, Features with Images, Steps/Process with Images, Portfolio Carousel with Images, and Enhanced Footer
- Rationale: Provides smooth user experience without page reloads while maintaining simplicity
- Pros: Fast loading, simple to maintain, no build process required
- Cons: Limited scalability for larger applications

**Styling Approach**
- Luminous neo-glass design with backdrop-filter: blur() for frosted glass effects
- Dark twilight gradient background (#030817 to #101a3a) with animated radial overlays (blue, purple, mint)
- Semi-transparent glass panels using CSS custom properties with subtle borders
- Cursor-reactive glow effects on hover using CSS variables and JavaScript mouse tracking
- Real stock images integrated throughout all sections
- Uses CSS Grid and Flexbox for responsive layouts
- Mobile-first responsive design with breakpoints at 768px and 480px
- Rationale: Professional luminous neo-glass aesthetic creates depth, interactivity, and visual interest
- Pros: Modern design, interactive hover effects, real imagery, no CSS framework overhead
- Cons: Backdrop blur may impact performance on older devices

**JavaScript Implementation**
- Vanilla JavaScript with ES6+ features
- Event-driven architecture using DOMContentLoaded
- Smooth scroll navigation for all CTA buttons and header navigation links
- Mouse tracking for glow effect positioning using CSS custom properties
- Dynamic header background on scroll for improved visibility
- Mobile menu toggle functionality
- Rationale: Lightweight approach suitable for interactive features while maintaining simplicity
- Pros: No framework overhead, fast execution, easy debugging, smooth animations
- Cons: Would require refactoring for complex state management

### Component Structure

**Swiper Carousel Integration**
- Portfolio section uses Swiper.js library (v11) via CDN
- Configuration includes autoplay, pagination, navigation controls, and responsive breakpoints
- Displays 1-3 slides based on viewport width
- Rationale: Swiper provides robust, touch-enabled carousel functionality
- Pros: Well-tested library, extensive features, mobile-optimized
- Cons: External dependency, adds ~50KB to page weight

**Interactive Elements**
- Fixed header with smooth scroll navigation to all sections
- Multiple CTA buttons with smooth scroll functionality
- Cursor-reactive glow effects on all cards and interactive elements
- Hover animations on images (scale effect) and overlays
- Mobile-responsive navigation toggle
- Rationale: Progressive enhancement approach with rich interactive features
- Pros: Enhanced user experience, visual feedback on interactions, smooth animations
- Cons: JavaScript required for full interactivity

### Design Patterns

**CSS Architecture**
- Global reset with box-sizing border-box
- Container pattern for consistent max-width (1200px)
- Utility-first approach with reusable classes (.section-title, .container)
- SVG icons embedded inline for features
- Rationale: Maintainable CSS structure without methodology overhead
- Pros: Simple to understand, easy to modify
- Cons: Could become difficult to manage at scale

**Visual Design System (Luminous Neo-Glass Theme - October 2025)**
- Dark twilight gradient base (#030817 → #101a3a) with animated radial overlays (electric blue #3b82f6, magenta #c084fc, mint #34d399)
- Glass panels: rgba(255, 255, 255, 0.05) with 12px backdrop blur and subtle borders
- Real stock photography integrated across features, process, and portfolio sections
- Gradient text effects on hero title using linear gradients
- Cursor-reactive spotlight glow effects on all interactive cards
- CSS custom properties (CSS variables) for consistent theming
- Fixed header with glassmorphic background that adapts on scroll
- Enhanced footer with three-column layout and glassmorphic styling
- Rounded corners (8-20px border-radius) throughout
- Smooth transitions (0.3-0.4s cubic-bezier) on all interactive elements
- Rationale: Luminous neo-glass creates professional, interactive experience with real imagery
- Pros: Modern aesthetic, interactive glow effects, real images, premium feel, consistent theming
- Cons: Requires modern browser support for backdrop-filter and CSS custom properties

## External Dependencies

### Third-Party Libraries

**Swiper.js (v11)**
- CDN: `https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css`
- Purpose: Carousel/slideshow functionality for portfolio section
- Integration: Loaded via CDN for both CSS and JS
- Configuration: Supports autoplay, pagination, navigation, and responsive breakpoints

### Asset Dependencies

**Fonts**
- System font stack: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif
- Rationale: Uses native system fonts for optimal performance
- Pros: Zero network requests, consistent with OS, fast rendering
- Cons: Less control over exact typography

**Images and Graphics**
- Real stock photography from royalty-free sources integrated throughout
- Inline SVG icons and logos in HTML for header, footer, and UI elements
- CSS-generated gradient backgrounds for visual effects
- Images stored in attached_assets/stock_images directory
- Rationale: Real imagery creates professional appearance while SVG icons ensure scalability
- Pros: Professional look with real photos, fully customizable icons, scalable graphics
- Cons: Image files add to page weight, requires optimization for best performance

### Browser APIs

**DOM APIs**
- querySelector/querySelectorAll for element selection
- addEventListener for event handling
- scrollIntoView for smooth navigation
- DOMContentLoaded for initialization timing

**No Backend or Database**
- This is a static frontend-only application
- No server-side processing, APIs, or data persistence
- Suitable for deployment on static hosting (GitHub Pages, Netlify, Vercel)