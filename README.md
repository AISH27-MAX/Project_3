CloudPulse — Responsive Product Pricing Cards

InternCircle Online Internship | Fullstack Web Development — Project 03

A responsive SaaS pricing table component featuring a Monthly/Yearly billing toggle, a highlighted Popular plan card, smooth hover lift transitions with reduced-motion support, and accessible keyboard controls.

Features

Interactive Billing Toggle: Native <button> controls with aria-pressed states switch all plan prices (data-monthly / data-yearly) and billing period labels (per month / per year) dynamically via JavaScript.

Highlighted Popular Plan: The Pro tier features a distinct border accent, a Popular badge ribbon, and automatically reorders to appear first on mobile viewports below 800px.

Smooth Hover Transitions & Reduced Motion: Cards elevate smoothly on hover (transform: translateY(-6px)) with deeper elevation shadows, while respecting @media (prefers-reduced-motion: reduce).

Accessible & High Contrast: Built with semantic HTML5 (<section>, <article>), visible :focus-visible outlines, and WCAG AA compliant color contrast (>= 4.5:1).

Tech Stack

HTML5: Semantic sectioning and data-* attributes for clean separation of pricing data from JavaScript logic.

CSS3: CSS Grid, custom properties (:root), Flexbox alignment, media queries (<= 800px), and reduced-motion queries.

JavaScript (ES6+): DOM state synchronization and accessible ARIA attribute updates.

Folder Structure

project-3-pricing/
├── index.html          # Semantic pricing section and plan cards
├── style.css           # CSS Grid layout, hover transitions, and responsive rules
├── script.js           # Monthly/Yearly billing toggle logic
├── images/
│   ├── monthly.png     # Screenshot of the Monthly billing view
│   └── yearly.png      # Screenshot of the Yearly billing view
└── README.md           # Project documentation


Screenshots

Monthly Billing View

Yearly Billing View

How to Run Locally

Clone or download this repository:

git clone https://github.com/AISH27-MAX/Project_3.git


Open the project folder in VS Code.

Open index.html in your browser or run it with the Live Server extension.
