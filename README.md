# CampusBite — Food Delivery Website Capstone

## Theme
Food Delivery App (Web Dev I Lab Assignment 5).

## Project description
CampusBite is a responsive, static food-delivery website concept designed for students and campus communities. It follows the food-delivery reference layout in the assignment PDF (page 7): hero/banner, location and category search, food categories, featured restaurants, promotional offers and customer testimonials. It also includes a newsletter/contact section and footer.

## Sections and features
- Semantic header, navigation, main, sections, articles and footer
- Skip-to-main-content accessibility link
- Hero banner with call-to-action and delivery highlights
- Location field and category selector
- Six food category cards
- Four featured restaurant cards with image alt text, ratings and delivery estimates
- Three student-focused promotional offer cards
- Three customer testimonials
- Required email newsletter form with label and validation
- Footer navigation, contact email and social links
- Hover transitions, shadows, responsive image cards and CSS keyframe animation

## Technologies
- HTML5
- CSS3
- Flexbox and CSS Grid
- CSS custom properties (`:root`)
- Media queries
- Google Fonts (DM Sans and Plus Jakarta Sans)

No JavaScript or backend is used, in line with the assignment's HTML5/CSS3-only requirement. Forms are front-end demonstration UI and do not submit to a real ordering or mailing service.

## Breakpoints
- Desktop: 1024px and above
- Tablet: 768px and below
- Compact/mobile: 560px and below

The layout uses a multi-column grid on larger screens and stacks into single-column content on small screens.

## Project structure
```text
campusbite-food-delivery-capstone/
├── index.html
├── style.css
├── README.md
└── images/
```

Food photography and profile images are loaded from Unsplash image URLs, and Google Fonts are loaded online. An internet connection is needed to display those remote assets. To make the project fully offline, download the images into `images/` and update the corresponding `src` URLs in `index.html`.

## How to run
1. Download and extract the project ZIP.
2. Open `index.html` in a web browser.
3. Resize the browser or use developer tools to test desktop, tablet and mobile layouts.

## Submission checklist
- [ ] Replace the sample contact email and content if your faculty requires personal details.
- [ ] Test all navigation links and responsive layouts.
- [ ] Capture `screenshot-desktop.png` and `screenshot-mobile.png` if required.
- [ ] Create a GitHub repository named `capstone-StudentName-lab5`.
- [ ] Push `index.html`, `style.css`, `README.md` and the `images/` folder.
- [ ] Add the repository link to your submission.

## Assignment alignment
This project addresses the Lab Assignment 5 requirements for semantic HTML, responsive design, Flexbox/Grid, forms, lists/navigation, images with meaningful alt text, custom styling, hover effects, CSS variables, media queries and documentation. The assignment's marking rubric allocates 2 marks each to layout & structure, responsiveness, visual design & styling, matching the expected design, and documentation & submission.
