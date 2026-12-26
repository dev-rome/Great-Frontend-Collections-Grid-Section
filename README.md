# Collections Grid Section

A responsive collections grid section built as part of a [GreatFrontEnd Projects](https://www.greatfrontend.com/projects) challenge. The project focuses on translating a provided visual design into a clean, responsive e-commerce section using semantic HTML and CSS.

## Preview

The section shows three collections as image cards. On mobile the cards stack in a single column. On tablet and desktop, a tall featured card sits on the left with two shorter cards stacked on the right.

## Built With

- HTML5 — Semantic structure and content
- CSS3 — Layout, styling, responsive behavior, and design tokens
- CSS Grid — Responsive card layout
- CSS Custom Properties — Reusable colors, typography, and font weight values
- Noto Sans — Primary typeface, loaded from Google Fonts

## Implementation Details

The section is labelled by its heading, and the cards are a list of links, so each whole card is clickable.

The grid is built mobile-first and uses 4 columns on mobile, 6 on tablet, and 12 on desktop. From tablet up, the first card spans two rows.

| Breakpoint | Layout |
| --- | --- |
| Mobile (below `48rem`) | Single column, stacked cards |
| Tablet (`48rem` and up) | Two halves, featured card spans two rows |
| Desktop (`64rem` and up) | Same layout with wider spacing and a capped width |

Each card has a gradient overlay, added with an `::after` pseudo-element, that keeps the white text readable over the photo. On hover, the photo zooms in slightly and the overlay darkens. Hover effects only apply on devices that support hover, and the zoom is turned off for people who prefer reduced motion.

## Project Structure

```text
├── README.md
├── css
│   └── style.css
├── data
│   └── collections.json
├── designs
├── img
│   └── favicon.ico
└── index.html
```

## What I Focused On

- Extracting design tokens from the Figma style guide into CSS custom properties
- Building a responsive layout with CSS Grid
- Using semantic, accessible HTML with descriptive alt text
- Adding hover and keyboard focus states
- Keeping the implementation simple and maintainable

## Getting Started

1. Clone the repository

```bash
git clone https://github.com/dev-rome/Great-Frontend-Collections-Grid-Section.git
```

2. Navigate to the project

```bash
cd Great-Frontend-Collections-Grid-Section
```

3. Open the project

Open `index.html` in your browser or use a local development server such as the VS Code Live Server extension.

## Live Demo

[View Live Site](https://gf-collection-grid-section.netlify.app/)

## Repository

[View Source Code](https://github.com/dev-rome/Great-Frontend-Collections-Grid-Section)

## Challenge

This project was completed as part of a GreatFrontEnd Projects frontend challenge.

[GreatFrontEnd Projects](https://www.greatfrontend.com/projects)

## Author

Dev-Rome

- GitHub: [@Dev-Rome](https://github.com/dev-rome)
- Portfolio: [jeromehaynes.com](https://jeromehaynes.com/)
- LinkedIn: [Jerome Haynes](https://www.linkedin.com/in/jerome-haynes/)
- X: [@rome_dev](https://x.com/rome_dev)
- 

If you have feedback or suggestions for improving the implementation, feel free to open an issue or reach out.
