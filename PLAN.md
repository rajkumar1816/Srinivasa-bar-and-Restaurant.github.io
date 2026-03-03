# Website Development Plan for Srinivasa Bar & Restaurant A/C

## Project Overview
- **Project Name:** Srinivasa Bar & Restaurant A/C Website
- **Type:** Single-page responsive restaurant website
- **Core Functionality:** Premium restaurant website with reservation form, menu display, gallery, and contact information
- **Target Users:** Customers looking for dining, reservations, and contact information

## Technical Stack
- HTML5 (Semantic structure)
- CSS3 (Custom styling with CSS variables)
- JavaScript (Form validation, smooth scroll, mobile menu)
- No external frameworks required

---

## File Structure
```
/srinivasa-restaurant/
├── index.html      # Main HTML file
├── styles.css     # All CSS styling
├── script.js      # JavaScript functionality
└── assets/        # Folder for images (using placeholder URLs)
```

---

## Sections to Implement

### 1. Header/Navigation
- Sticky navigation bar
- Logo (Restaurant name)
- Nav links: Home, About, Menu, Services, Gallery, Reservation, Contact
- Mobile hamburger menu
- WhatsApp floating button (fixed position)

### 2. Hero Section
- Full-width background with food banner (Chicken Mandi style)
- Restaurant name prominently displayed
- Tagline: "Where Taste Meets Celebration"
- Two CTA buttons: "View Menu" and "Book a Table"

### 3. About Us Section
- Restaurant description
- Key highlights: Ambience, Family-friendly, Live music, Premium bar
- Professional description text

### 4. Menu Highlights Section
- Menu cards for: Chicken Mandi, Chicken Biryani, Chicken Wings, Beer & Cocktails, Wine Selection, Desserts
- Hover zoom effect on food images
- Price display

### 5. Services Section
- Icon-based service display: Dine-In, Drive-Through, No-Contact Delivery, Takeaway, Catering

### 6. Special Features Section
- Feature cards: Fireplace, Live Music, Happy Hour, Free Wi-Fi, Free Parking, Family Friendly, Braille Menu

### 7. Gallery Section
- Grid layout with 3 images: Mandi platter, Beer glass, Biryani bowls
- Lightbox popup on click

### 8. Reservation Section
- Form fields: Name, Phone, Number of Guests, Date, Time, Special Requests
- Form validation
- Submit button with success message

### 9. Reviews Section
- 3-4 testimonial cards with quotes
- Customer names

### 10. Contact Section
- Google Maps embed placeholder
- Address, Phone, Opening Hours
- Social media icons

### 11. Footer
- Quick Links
- Contact Info
- Copyright
- Designed by attribution

---

## Design Specifications

### Color Palette
- Primary Dark: #1a1a1a (dark background)
- Secondary Dark: #2d2d2d (card backgrounds)
- Gold Accent: #d4af37 (highlights, buttons)
- Warm Yellow: #f5a623 (accents)
- White: #ffffff (text)
- Light Gray: #f5f5f5 (section backgrounds)

### Typography
- Headings: 'Playfair Display' (elegant serif)
- Body: 'Poppins' (clean readable)

### Animations
- Smooth scroll behavior
- Fade-in on scroll (scroll reveal)
- Hover effects on cards and buttons
- Menu card zoom on hover

---

## Implementation Steps

1. Create project folder structure
2. Create index.html with all sections
3. Create styles.css with all styling
4. Create script.js with functionality
5. Verify all external resources (fonts, icons)
6. Test responsive behavior

---

## External Resources to Use
- Google Fonts: Playfair Display, Poppins
- Font Awesome for icons
- Unsplash/placeholder images for food photos

---

## Acceptance Criteria
- [x] All 10 sections implemented
- [x] Fully responsive (mobile, tablet, desktop)
- [x] Form validation working
- [x] Smooth scroll navigation
- [x] Sticky header on scroll
- [x] WhatsApp floating button visible
- [x] Gallery lightbox functional
- [x] Mobile menu toggle working
- [x] All hover animations working
