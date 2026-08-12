# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshots/screenshot.png)

### Links

- Solution URL: [repo](https://github.com/otaviozerotwo/Social-links-profile)
- Live Site URL: [deploy](https://social-links-profile-five-blue-78.vercel.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- Parcel (for build project and compile SASS)
- SASS

### What I learned

In this challenge I learned that it's possible to pass two properties as transition values.
I needed this to make the hover effect of the links smoother.

```css
.link {
    /*another properties*/
    transition: background-color 0.4s ease, color 0.4s ease;
    
    &:hover {
      background-color: var(--color-green);
      color: var(--color-gray-900);
    }
  }
```

### Continued development

I want to continue practicing layout design patterns so I can apply them with different technologies.


## Author

- GitHub - [@otaviozerotwo](https://github.com/otaviozerotwo)
- Frontend Mentor - [@otaviozerotwo](https://www.frontendmentor.io/profile/otaviozerotwo)