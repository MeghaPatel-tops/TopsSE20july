# Project: Cinematic Animated Coffee Café Website

Act as a senior frontend developer, creative web designer, and GSAP animation specialist.

Create a premium, modern, visually stunning and fully responsive café website using ONLY:

- HTML5
- CSS3
- Vanilla JavaScript
- GSAP (GreenSock Animation Platform)
- GSAP ScrollTrigger

Do not use React, Bootstrap, Tailwind CSS, or other frontend frameworks.

## 1. Website Theme and Design

Create a luxury specialty coffee café website.

Design direction:
- Premium coffee brand aesthetic.
- Dark espresso brown, coffee beige, caramel, cream and black colors.
- Cinematic photography.
- Smooth scrolling.
- Minimal typography.
- Large headings and elegant layouts.
- Professional spacing and modern animations.
- Use a combination of serif headings and clean sans-serif body fonts.

Brand name: COFFEE CRAFT.

## 2. Hero Section – Main Coffee Drop Animation

This is the most important feature of the website.

Create a full-screen hero section (100vh).

Visual layout:
- Dark coffee-colored background.
- Large heading: "EVERY DROP TELLS A STORY."
- Subtitle: "Experience the art of perfectly brewed coffee."
- A beautiful transparent or ceramic coffee cup positioned near the center.
- Coffee drops should fall from the top of the screen.

Animation sequence:

1. Start with an empty coffee cup.
2. Small coffee droplets appear from the top of the screen.
3. Droplets fall vertically using GSAP animations.
4. Each drop should follow a natural falling motion with slight variations in speed.
5. Drops should visually enter the cup opening.
6. When droplets reach the cup, trigger small splash or ripple effects.
7. Gradually increase the coffee liquid level inside the cup.
8. Use a liquid shape with realistic movement or an SVG clip-path.
9. Add subtle steam rising from the filled cup.
10. After the cup is filled, hold the final composition briefly.

IMPORTANT:
- The falling drops must appear to enter the cup, not disappear randomly.
- Coordinate the drop positions with the cup opening.
- The liquid must visually rise inside the cup.
- Use SVG clipping, CSS shapes or masks for the liquid effect.
- Avoid unrealistic bouncing.
- Make the animation smooth, cinematic and premium.

## 3. Scroll-Based Cup Transition

Use GSAP ScrollTrigger.

When the user scrolls down from the hero section:

- The filled coffee cup should smoothly move downward.
- Scale the cup slightly.
- Transition the background from dark brown to warm cream.
- The cup should visually continue into the next section.
- The cup should transform into or align with the first coffee product presentation.
- Create a continuous visual storytelling experience between the sections.

The cup must not suddenly disappear or jump to another position.

## 4. Product Section – Our Coffee Collection

Create a premium product showcase.

Heading:
"CRAFTED TO PERFECTION"

Subtitle:
"Discover the perfect blend for every coffee moment."

Display 4–6 coffee products:

1. Espresso – ₹149
2. Cappuccino – ₹179
3. Caramel Latte – ₹199
4. Mocha – ₹219
5. Cold Coffee – ₹189
6. Americano – ₹129

Every product card should contain:
- High-quality coffee image.
- Product name.
- Short description.
- Price.
- Add to Cart button.
- Subtle hover animation.

Design the cards with a modern editorial layout, not generic ecommerce boxes.

Add scroll-reveal animations for the products.

## 5. About Us Section

Heading:
"MORE THAN JUST COFFEE"

Content:
"We believe every cup tells a story. From carefully selected coffee beans to perfectly balanced brewing techniques, we bring passion and craftsmanship into every sip."

Include:
- Large café photography.
- Text and image split layout.
- Animated statistics:
  - 10+ Years of Experience
  - 25+ Coffee Varieties
  - 10K+ Happy Customers

Use scroll-triggered counters and image reveal effects.

## 6. Coffee Experience Section

Create a visually interesting section with:
- Coffee beans background details.
- Large typography.
- Animated coffee-related illustrations.
- Text about fresh beans, brewing techniques and quality.
- Parallax image movement.

## 7. Gallery Section

Create an elegant responsive gallery containing:
- Coffee preparation.
- Coffee beans.
- Café interior.
- Barista making coffee.
- Coffee cups and desserts.

Use staggered reveal animations.

## 8. Testimonials Section

Heading:
"WHAT OUR CUSTOMERS SAY"

Create 3 testimonial cards with:
- Customer name.
- Review.
- Star rating.
- Small profile image.

Use smooth slider animation or a simple JavaScript carousel.

## 9. Contact and Location Section

Include:
- Café address placeholder.
- Opening hours.
- Phone number placeholder.
- Email placeholder.
- Contact form.
- Google Maps embed placeholder.

## 10. Footer

Create a premium dark footer containing:

- COFFEE CRAFT logo.
- Short brand description.
- Quick navigation links.
- Menu links.
- Contact details.
- Social media icons.
- Newsletter subscription form.
- Copyright text.

Add subtle hover animations to footer links.

## 11. Navbar

Create a sticky transparent navbar.

Include:
- Logo: COFFEE CRAFT.
- Home.
- Menu.
- About.
- Gallery.
- Contact.
- Order Now button.

Navbar behavior:
- Transparent over the hero.
- Changes to a solid dark background on scroll.
- Smooth scrolling navigation.
- Responsive mobile hamburger menu.

## 12. Animation Requirements

Use GSAP and ScrollTrigger extensively but intelligently.

Required animations:
- Falling coffee drops.
- Cup filling liquid animation.
- Steam animation.
- Hero text entrance animation.
- Cup transition between sections.
- Scroll-based parallax.
- Product card stagger animation.
- Image reveal animations.
- Number counter animations.
- Smooth navbar transitions.
- Button hover effects.
- Section reveal animations.

Animation performance:
- Use transform and opacity wherever possible.
- Avoid excessive DOM elements.
- Clean up ScrollTrigger instances when necessary.
- Respect prefers-reduced-motion.
- Ensure mobile performance.
- Avoid scroll hijacking.

## 13. Responsive Design

The website must work on:
- Desktop.
- Laptop.
- Tablet.
- Mobile.

On mobile:
- Adjust cup dimensions and animation positions.
- Ensure drops land inside the cup.
- Simplify complex animations where necessary.
- Stack product cards.
- Use a mobile-friendly navbar.
- Prevent horizontal overflow.

## 14. Project Structure

Create these files:

coffee-craft/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   ├── hero-coffee.jpg
│   ├── espresso.jpg
│   ├── cappuccino.jpg
│   ├── latte.jpg
│   ├── mocha.jpg
│   └── gallery/
└── README.md

## 15. Development Instructions

Work in the following phases:

Phase 1: Create complete HTML structure.

Phase 2: Create the responsive design and visual styling.

Phase 3: Implement the falling coffee drops and cup filling animation.

Phase 4: Implement the cup transition between hero and product sections.

Phase 5: Implement all remaining sections and GSAP animations.

Phase 6: Optimize mobile responsiveness and performance.

Phase 7: Test the complete website and fix all errors.

IMPORTANT FINAL REQUIREMENTS:

- Do not create a basic template website.
- Focus on premium visual quality and cinematic storytelling.
- The falling coffee drops and cup filling animation are the main priority.
- Make the animation feel physically connected to the coffee cup.
- Maintain consistent color, typography and spacing throughout the website.
- Write clean, reusable and properly commented HTML, CSS and JavaScript.
- Do not leave incomplete sections or placeholder buttons without functionality.
- Ensure the final result is a complete, polished, working café website.