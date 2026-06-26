# Fashion Clothes — E-Commerce Storefront UI

A multi-page fashion e-commerce front-end — home, category browsing (Men/Women/Children/Jewelry), cart, login, and signup — built with vanilla HTML, CSS, and JavaScript.

🔗 **Live Demo:** https://nouman-qamar.github.io/Fashion-Clothes/

## Pages
- **Home** (`index.html`) — banners, featured products, category icons, blog/testimonials
- **Categories** (`categories/`) — Men, Women, Children, Jewelry — each with sub-category grid + product listings
- **Cart** (`cart.html`) — shopping cart UI
- **Login / Signup** (`login.html`, `signup.html`) — auth UI

## Bugs Fixed
- `categories/men.html` and `categories/children.html` used `./assets/...` paths, but those pages live one folder deep — should be `../assets/...`. This was silently breaking **all** CSS, the logo, and every image on both pages.
- 18 sub-category thumbnail images (Men/Women/Children) pointed at files that were never in the repo. Remapped each to an existing, relevant product photo already in `assets/images/products/`.

## Tech Stack
`HTML5` · `CSS3` · `Vanilla JavaScript` · Ionicons (CDN)

## Project Structure
```
├── index.html
├── cart.html / login.html / signup.html
├── categories/
│   ├── men.html
│   ├── women.html
│   ├── children.html
│   └── jewelry.html
└── assets/
    ├── css/      # one stylesheet per page + shared style-prefix.css
    ├── js/
    └── images/   # products, banners, icons, logo
```

## Run It Locally
```bash
git clone https://github.com/Nouman-Qamar/Fashion-Clothes.git
cd Fashion-Clothes
python3 -m http.server 8000
```
