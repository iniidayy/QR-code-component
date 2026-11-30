# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

#### DESKTOP

![website appearance in mode desktop](./images/screenshot-desktop.png)

#### MOBILE

![website appearance in mode mobile](./images/screenshot-mobile.png)

### Links

- Solution URL: [Add solution URL here](https://github.com/iniidayy/QR-code-component)
- Live Site URL: [Add live site URL here](https://iniidayy.github.io/QR-code-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- `rem` units with a `62.5%` root font size
- `clamp()` for responsive spacing
- [Outfit](https://fonts.google.com/specimen/Outfit) via Google Fonts (weights 400 and 700)

### What I learned

**1. Keeping a footer at the bottom without "magic numbers"**
At first I centered the card with `height: calc(100vh - 19px)` on `main`, where 19px was the footer's height measured by hand. That breaks as soon as the footer's size changes. I learned that making `body` a flex column and giving `main` `flex: 1` lets the browser share the space for me:

```css
body {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

main {
  flex: 1;
}
```

Using `min-height` instead of `height` also means the page can grow when the content is taller than the screen.

**2. Making images responsive without distorting them**
A fixed `288px` image doesn't shrink on small screens. Using `width: 100%` with a `max-width` fixes that. I also found out that `object-fit: cover` can crop an image, which would be a problem for a QR code that must stay fully visible.

**3. Accessible links**
I first removed the underline and kept the same color as the surrounding text, which made the links hard to recognize, especially on touch devices where there is no hover. I learned to keep a visible difference in the normal state and to add `:hover` and `:focus-visible` styles so keyboard users know where they are.

**4. Loading only the font weights I use**
What I load in Google Fonts (`400;700`) should match what I use in CSS (`font-weight: 700`). Otherwise the browser has to fake a weight or I download files I never use.

### Continued development

- Learn `prefers-reduced-motion` so transitions respect users who turn off animations.
- Get more comfortable testing against the design at different widths (320px, 375px, 1440px) and with browser text zoom.
- Decide on a consistent unit strategy (`rem` vs `px`) for every property.
- Practice writing a README and deploying a project from start to finish.

### Useful resources

- [MDN Web Docs](https://developer.mozilla.org) - I used it to look up Flexbox, `flex`, `aspect-ratio`, `clamp()`, and `:focus-visible`.
- [Google Fonts](https://fonts.google.com/specimen/Outfit) - It helped me understand how to request specific font weights.
- [Frontend Mentor style guide](https://www.frontendmentor.io) - It gave me the colors, font, and sizes to follow.

### AI Collaboration

I used Claude as a mentor through the project's `AGENTS.md` file.

- **How I used it:** I uploaded my HTML and CSS after each round of changes and asked for a review. Claude pointed out which parts were wrong or missing and asked guiding questions, but I wrote the code myself.
- **What worked well:** The hints made me investigate the cause of problems (like the footer and scrollbar issue) instead of copying a fix. I improved the code step by step over several rounds.
- **What was harder:** Some hints were open-ended, so I had to experiment and read MDN to find the answer.
- I also asked Claude to help draft this README from the changes I made during the project.

## Author

- GitHub - [@iniidayy](https://github.com/iniidayy)
- Frontend Mentor - [@iniidayy](https://www.frontendmentor.io/profile/iniidayy)
