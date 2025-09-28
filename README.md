# Frontend Mentor - Bento grid solution

This is a solution to the [Bento grid challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/bento-grid-RMydElrlOj). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size

### Links

- Live Site URL: [https://profound-capybara-d2e41b.netlify.app/](https://profound-capybara-d2e41b.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

```css
main {
    margin-top: 5.2rem;
    margin-bottom: 4rem;
    width: min-content;
    display: grid;
    grid-template-areas: 
        "create sm sm schedule"
        "create inner inner schedule"
        "ai inner inner schedule"
        "ai c56 grow grow";
}
```
* Grid-template-areas for positioning the grid items, makes it much easier to do instead of grid-temp-colums/rows...

### Continued development

Continue challenging myself with grid layouts.

## Author

- Frontend Mentor - [@lemz100](https://www.frontendmentor.io/profile/lemz100)

