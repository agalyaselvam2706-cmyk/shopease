# ShopEase 🛍️

A modern, fully responsive e-commerce website built with **React (Vite)** and **Bootstrap 5**.

## Folder Structure

```
shopease/
├── index.html                  # HTML entry point
├── package.json                # Dependencies & scripts
├── vite.config.js              # Vite configuration
└── src/
    ├── main.jsx                 # React entry point (mounts <App />)
    ├── App.jsx                  # Routes & layout (Navbar + Footer)
    ├── index.css                # Global styles & animations
    ├── context/
    │   └── CartContext.jsx      # Global cart state (Context API)
    ├── data/
    │   └── products.js          # Sample product data
    ├── components/
    │   ├── Navbar/Navbar.jsx
    │   ├── Footer/Footer.jsx
    │   ├── ProductCard/
    │   │   ├── ProductCard.jsx
    │   │   └── StarRating.jsx
    │   └── Testimonial/TestimonialCard.jsx
    └── pages/
        ├── Home.jsx              # Hero, featured products, categories, testimonials
        ├── Products.jsx          # Product list, search & filters
        ├── ProductDetails.jsx    # Gallery, description, add to cart
        ├── Cart.jsx              # Cart items, quantity, totals
        ├── About.jsx
        ├── Contact.jsx           # Contact form, address, phone
        └── NotFound.jsx          # 404 page
```

## Setup & Run

1. Extract the project folder.
2. Open a terminal inside the `shopease` folder.
3. Install dependencies:
   ```
   npm install
   ```
4. Start the development server:
   ```
   npm run dev
   ```
5. Open the URL shown in the terminal (usually `http://localhost:5173`).

## Build for production

```
npm run build
npm run preview
```

## Notes

- All product images use Unsplash URLs (requires internet connection to load).
- Cart state is in-memory (resets on page reload) using React Context + useReducer.
- Fully responsive using Bootstrap 5 grid and custom CSS in `src/index.css`.
