# ⚡ ShopSwift — Mini E-Commerce Store

A full-stack online shopping site: browse products, search and filter by category, manage a cart, and check out with card, UPI, cash on delivery or EMI. The product catalogue and orders are served by a Node.js + Express REST API.

### 🔗 Live demo: **https://shopswift-21mv.onrender.com**

> Hosted on Render's free plan: if the site has been idle, the first load can take up to a minute while the server wakes up.

---

## ✨ Features

- **Product catalogue** loaded from the backend API, with ratings, discounts, stock and badges
- **Search and category filters**: Electronics, Computers, Footwear, Kitchen, Books & Readers, Clothing, Home
- **Shopping cart**: add, remove and change quantities; the cart is saved in the browser so it survives a refresh
- **Buy Now** for a single product
- **Checkout** with a choice of payment method, including **EMI plans** with the monthly amount calculated for each tenure
- **Order placement** through the API, with an order ID, status and estimated delivery date
- **Order confirmation** screen with a confetti animation and toast notifications
- Responsive design for mobile and desktop

## 🛠 Tech stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (Fetch API) |
| Backend | Node.js, Express.js |
| Storage | In-memory product catalogue and orders; cart in `localStorage` |
| Hosting | Render |

## 🌐 API endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | All products (optional `?category=` filter) |
| GET | `/api/products/:id` | A single product |
| POST | `/api/orders` | Place an order |
| GET | `/api/orders/:id` | Look up an order by ID |

## 📁 Project structure

```
shopswift/
├── index.html    ← All pages: shop, cart, checkout, confirmation
├── style.css     ← All styles
├── script.js     ← Frontend logic: products, search, cart, checkout, EMI
├── server.js     ← Express server and REST API
└── package.json
```

## ▶️ Run locally

```bash
npm install
npm start
# open http://localhost:3000
```

## 👤 Author

**Govula Goutham Reddy** — B.Tech CSE, SR University

[GitHub](https://github.com/govulagouthamreddy) · [LinkedIn](https://www.linkedin.com/in/govulagouthamreddy)
