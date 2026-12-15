# React E-Commerce Store

A responsive e-commerce frontend built with React. The application demonstrates a product discovery and shopping flow, including category browsing, product details, search, cart management, and a checkout interface.

Product and category data are served locally through JSON Server, making this a self-contained learning and portfolio project without a production commerce backend or payment integration.

## Features

- **Product catalogue:** Browse products across Fridges, Kettles, and Televisions.
- **Category browsing:** View products by category.
- **Product details:** Explore product descriptions, specifications, features, price, and displayed stock information.
- **Search:** Search the product dataset and view matching results.
- **Shopping cart:** Add items, change quantities, remove products, and clear the basket.
- **Persistent cart:** Keep cart contents in browser `localStorage` between visits.
- **Checkout interface:** Collect basic customer and shipping details and navigate to an order confirmation screen.
- **Responsive UI:** Component-level styling with Styled Components.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, JavaScript |
| Routing | React Router DOM |
| State management | React Context API, `useReducer` |
| Styling | Styled Components |
| Icons | React Icons |
| Build tool | Vite |
| Mock REST API | JSON Server |
| Data persistence | Browser `localStorage` for cart state |

## Screenshots

A look at the main shopping experience, from product discovery to checkout.

| Screen | Preview |
| --- | --- |
| Homepage | ![E-commerce homepage](screenshots/homepage.png) |
| Product catalogue | ![Product catalogue](screenshots/product-catalog.png) |
| Product details | ![Product details](screenshots/product-details.png) |
| Search results | ![Product search results](screenshots/search-results.png) |
| Shopping cart | ![Shopping cart](screenshots/shopping-cart.png) |
| Checkout | ![Checkout interface](screenshots/checkout.png) |

## Application Structure

```text
.
├── public/
│   └── assets/                  # Product images
├── screenshots/                # Application screenshots
├── src/
│   ├── components/              # Pages and UI components
│   ├── contexts/
│   │   ├── CartContext.jsx      # Shared cart state and actions
│   │   └── CartReducer.jsx      # Cart state transitions
│   ├── db/
│   │   └── db.json              # Mock categories and product data
│   ├── App.jsx                  # Routes and category loading
│   ├── fetcher.js               # JSON Server request helpers
│   └── main.jsx                 # Application entry point
├── db.json                      # Default JSON Server sample file
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (14 or later)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/MHMD304/ecommerce_site_in_react.git
cd ecommerce_site_in_react
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the mock API

In a terminal at the project root, run:

```bash
npx json-server --watch src/db/db.json --port 3000
```

The frontend expects the API at `http://localhost:3000`. The JSON Server command intentionally points to `src/db/db.json`, which contains this project's product and category data.

### 4. Start the React application

In a second terminal:

```bash
npm run dev
```

Open the local URL shown by Vite (typically `http://localhost:5173`).

## Main Routes

| Route | Purpose |
| --- | --- |
| `/` | Home page |
| `/products` | Product catalogue |
| `/products/:pid` | Product details |
| `/categories/:cid` | Products in a category |
| `/search` | Search results |
| `/basket` | Shopping cart |
| `/checkout` | Checkout form |
| `/confirmOrder` | Order confirmation screen |

## Cart State Management

The cart is shared across the application through React Context. A reducer handles the main cart actions:

- `ADD` — add a product or increase its quantity.
- `INCQTY` — increase an item's quantity.
- `DECQTY` — decrease quantity and remove the item when it reaches zero.
- `REMOVE` — remove an item from the cart.
- `CLEAR` — empty the cart.

Cart contents are serialized to `localStorage` so they can be restored when the application is opened again.

## Available Scripts

- `npm run dev` — start the Vite development server.
- `npm run build` — create a production build.
- `npm run preview` — preview the production build.
- `npm run lint` — run ESLint.

## Project Scope

This project focuses on frontend application structure and shopping-flow interactions. JSON Server provides mock product data; the checkout screen is a UI flow and does not process payments or create a real order in a production backend. Product stock values are displayed from the mock dataset.

---

**Author:** [Mohammad Al Soliman](https://github.com/MHMD304)  
**Repository:** [MHMD304/ecommerce_site_in_react](https://github.com/MHMD304/ecommerce_site_in_react)
