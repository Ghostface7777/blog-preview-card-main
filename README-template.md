# Frontend Mentor — Blog Preview Card

This repository contains my solution to the Blog Preview Card challenge on Frontend Mentor: https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS

## Table of contents

- [Overview](#overview)
- [The challenge](#the-challenge)
- [Screenshot](#screenshot)
- [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

This project is a small, responsive card component that previews a blog post. The objective was to closely reproduce the provided design, use semantic HTML, and implement layout and styling with modern CSS (custom properties, flexbox, and responsive rules).

### The challenge

Recreate the blog preview card design so it is:

- Visually close to the reference layout
- Responsive and readable on mobile and desktop
- Implement hover and focus states for interactive elements
- Accessible (semantic markup and reasonable defaults)

### Screenshot

![](./screenshot.jpg)

*(Replace the screenshot above with your own capture of the finished page.)*

### Links

- Solution URL: https://your-solution-url.com
- Live Site URL: https://your-live-site-url.com

## My process

### Built with

- Semantic HTML5 (`header`, `main`, `footer`, `figure`, `figcaption`)
- CSS custom properties for color and spacing
- Flexbox for layout inside the card
- Responsive, mobile-first approach
- Google Fonts (`Figtree`)

### What I learned

- How to structure a compact, semantic card component using HTML5 elements.
- Using CSS custom properties to keep color and spacing consistent.
- Techniques for making images fit their containers (`object-fit: cover`) and preventing overflow with `overflow: hidden` on parent elements.
- How to implement a layered shadow effect to mimic the reference design using `box-shadow` and an offset pseudo-element.
- Importance of providing fallback font stacks and using `&display=swap` with Google Fonts to improve perceived text load performance.
- Small accessibility improvements such as using a `<time datetime="2023-12-21">` element for dates and meaningful `alt` attributes for images.

### Continued development

- Add keyboard focus styles to match hover states more precisely and ensure high contrast.
- Improve responsive spacing for very wide screens and add small animations for hover interactions.
- Add automated visual regression testing (Chromatic or Percy) if integrating into a larger workflow.
- Experiment with CSS container queries to adapt card internals based on available width.

### Useful resources

- Frontend Mentor challenge: https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS
- Google Fonts (Figtree): https://fonts.google.com/specimen/Figtree
- MDN — Responsive design and `object-fit`: https://developer.mozilla.org/
- WebAIM — Accessibility basics: https://webaim.org/

## Author

- Name: Tahir Diallo
- Frontend Mentor: @yourusername (replace with your profile)


If you’d like to use this project as part of your portfolio, please update the links above with your live URL and solution URL.

## Acknowledgments

- Thanks to Frontend Mentor for the challenge and design reference.
- Inspiration and small implementation tips from MDN and WebAIM articles linked above.

