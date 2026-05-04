# Codexa Landing Page - Desktop Recreation

A desktop-first HTML/CSS recreation of the Codexa AI code editor landing page. This project recreates the visual design and structure of the original Codexa website without animations, interactions, or responsive design.

## Project Overview

This is a faithful recreation of the Codexa landing page using only HTML and CSS. The focus is on visual accuracy, proper structure, typography, color matching, and spacing - not on functionality or interactivity.

## Sections Recreated

✅ **1. Top Navigation Bar**
- Logo with gradient styling
- Navigation links (Features, Pricing, Changelog, Docs)
- Download CTA button
- Dark background with border

✅ **2. Hero Section**
- Large headline "The AI Code Editor"
- Descriptive subtitle
- Dual CTA buttons (Primary + Secondary)
- Hero image with shadow effect

✅ **3. Trusted By / Logos**
- Company logos grid (6 companies)
- Hover effects on logos
- Centered layout

✅ **4. Feature Sections (3 blocks)**
- Two-column layout with alternating image/text positions
- Multiple feature sections showcasing different capabilities
- Feature lists with checkmarks

✅ **5. Feature Cards Section**
- 4-column grid layout
- Cards with icons, titles, and descriptions
- Hover effects with blue border and shadow

✅ **6. Testimonials**
- 3-column grid of testimonial cards
- Quote, author name, and role
- Consistent styling with border effects

✅ **7. Use Cases / Stories**
- 3 use case cards with emoji icons
- Descriptive text for each use case
- Hover effects

✅ **8. Changelog / Updates**
- Timeline-style changelog
- Date, title, and description for each update
- Left border accent in accent color

✅ **9. Team / About**
- Two-column layout with image and text
- Team description
- CTA button

✅ **10. Final CTA**
- Large gradient background (blue to purple)
- Bold heading
- Large CTA button with dark styling

✅ **11. Footer**
- 4-column layout with different link categories
- Footer bottom with copyright info
- Hover effects on links

## Design Details

### Colors Used

```css
--primary-dark: #0f0f0f (Main background)
--secondary-dark: #1a1a1a (Secondary background)
--text-light: #ffffff (Main text)
--text-gray: #a0a0a0 (Secondary text)
--accent-blue: #0ea5e9 (Primary accent)
--accent-purple: #8b5cf6 (Secondary accent)
--border-color: #333333 (Borders)
```

### Typography

- **Font Family**: System fonts (-apple-system, BlinkMacSystemFont, 'Segoe UI', 'Helvetica Neue', sans-serif)
- **Hero Title**: 3.5rem, font-weight 700
- **Section Headings**: 2.5rem, font-weight 700
- **Body Text**: 1rem, line-height 1.6
- **Accent Text**: Gray (#a0a0a0) for secondary information

### Key Design Elements

- **Dark Theme**: Primary dark background (#0f0f0f) with secondary dark accents (#1a1a1a)
- **Accent Colors**: Blue (#0ea5e9) and Purple (#8b5cf6) for interactive elements
- **Spacing**: Consistent padding (2rem, 4rem) and gaps
- **Borders**: Subtle gray borders (#333333) with blue hover states
- **Shadows**: Dark shadows (rgba(0,0,0, 0.6-0.8)) for depth
- **Border Radius**: 6-12px for rounded corners
- **Hover Effects**: Border color change to blue, subtle shadows

## Technical Stack

- **HTML5**: Semantic markup structure
- **CSS3**: Modern CSS with CSS Custom Properties (Variables)
- **No Dependencies**: Pure HTML and CSS, no frameworks
- **No JavaScript**: All styling and structure is CSS-based
- **No Animations**: Static design as per requirements

## File Structure

```
dev-tool-cursor/
├── index.html
├── styles.css
└── README.md
```

## How to View

1. Clone or download this repository
2. Open `index.html` in a web browser
3. The page is fully styled and ready to view

## Responsive Notes

While the primary focus is desktop-first, the CSS includes responsive breakpoints at 1024px for tablet viewing. This is included for convenience but the main design target is desktop (1400px max-width).

## Images

The page uses images from the original Cursor website via their CDN:
- Hero section screenshot
- Feature demonstration images
- Team photo

These are loaded directly from the original website's image CDN for visual accuracy.

## Fonts and Styling Matching

- Matched the clean, modern sans-serif typography of the original design
- Replicated the dark theme color palette exactly
- Copied the spacing and padding proportions
- Used gradient effects for the logo (blue to purple)
- Maintained consistent button styling throughout
- Implemented hover states for interactivity (without animations)

## Notes

- This is a desktop-only design (1400px max-width container)
- No JavaScript or animations (as per requirements)
- No TailwindCSS or other CSS frameworks
- All styling is done with vanilla CSS and CSS variables
- Semantic HTML structure throughout
- Proper contrast ratios for accessibility

## Future Enhancements

If this were to be enhanced, the following could be added:
- Smooth scroll behavior
- Hover animations on buttons and cards
- Mobile responsive design
- JavaScript interactions (dropdown menus, etc.)
- Additional image optimization
- Accessibility improvements (ARIA labels, keyboard navigation)

## License

This is a design recreation for educational purposes.

---

**Created**: May 2026
**Status**: Completed - All 11 sections implemented
