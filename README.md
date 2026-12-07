<div align="center">

# 🍔 J&J Burger Shop

**The front end of a burger restaurant: menu, cart, checkout and orders, built with React.**

[**Live demo**](https://jadino27.github.io/J-JBurgerShop/) · [Screenshots](#screenshots) · [Run it locally](#run-it-locally)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-6-CA4245?logo=reactrouter&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?logo=framer&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/deployed_on-GitHub_Pages-222?logo=githubpages&logoColor=white)

![Home page](docs/screenshots/home.jpg)

</div>

## Pages

| Page | What it does |
|---|---|
| **Home** | animated hero, the menu with three burgers and an "added to cart" popup, and a section about the founder |
| **Cart** | quantity buttons for each burger, with subtotal, tax, shipping and total |
| **Shipping** | delivery address form; the state list follows the chosen country (`country-state-city`) |
| **My orders** and **Order details** | table of past orders and the detail of one order |
| **Login** | sign-in and sign-up tabs |
| **Profile**, **About**, **Contact** | user page, the story of the shop, and a contact form |

The site is front end only: there is no back end, so orders and logins are placeholders.

## Screenshots

| Menu | Cart |
|---|---|
| ![Menu](docs/screenshots/menu.jpg) | ![Cart](docs/screenshots/cart.jpg) |

| Contact |
|---|
| ![Contact](docs/screenshots/contact.jpg) |

## Built with

React 18 and React Router 6, Sass for the styles, Framer Motion for the animations, MDB UI Kit and Bootstrap for the
login tabs and the dropdown menu, React Icons and Font Awesome for the icons, `reactjs-popup` and `country-state-city`.

## Run it locally

```bash
npm install
npm start          # development server on http://localhost:3000/J-JBurgerShop
npm run deploy     # build and publish to GitHub Pages (gh-pages branch)
```

## Credits

Final project of the IBM SkillUp full-stack web development course (2023). It starts from the course's starter
template, where most pages were empty placeholders; the pages, styles and content were written by Jad Mahmoud.
