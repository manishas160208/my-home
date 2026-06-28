# 🌿 AgriStock — Smart Agri Inventory Management System

A complete, attractive single-file web app to manage agricultural inventory, suppliers, purchases, sales, and forecasts.

## 🚀 How to run

Just **double-click `index.html`** — it opens in any modern browser. No server, no install.

### Demo login
- **Email:** `admin@agristock.farm`
- **Password:** `farm123`

## ✨ Features

- 🔐 **Authentication** — login / logout
- 📊 **Dashboard** — KPIs, sales vs purchases chart, category breakdown, low-stock alerts, recent activity
- 📦 **Inventory Management** — searchable / filterable product list with stock status
- ➕ **Add Product** — full product form with thresholds
- 🚜 **Supplier Management** — add & view supplier cards
- 🧾 **Purchase Entry** — records purchases and auto-increases stock
- 💰 **Sales Entry** — records sales and auto-decreases stock (blocks oversell)
- 📈 **Reports & Forecast** — revenue/profit KPIs, sales-by-product chart, 30-day moving-average forecast
- ⚠️ **Low Stock Alerts** — automatic, threshold-based
- 💾 **Persistence** — uses your browser's localStorage (data survives reloads)

## 🗂 Suggested Spring Boot backend structure (for production)

```
src/main/java
├── controller   → REST endpoints (/products, /suppliers, /purchases, /sales, /inventory)
├── service      → business logic
├── repository   → JPA repositories
├── entity       → User, Product, Supplier, Purchase, Sale, Inventory
├── dto          → request/response DTOs
├── config       → security, CORS, swagger
└── exception    → global handlers
```

### REST APIs
- `POST /products` — add product
- `GET  /products` — list products
- `POST /suppliers` — add supplier
- `POST /purchases` — record purchase
- `POST /sales` — record sale
- `GET  /inventory` — current stock

### Database tables
`users`, `products`, `suppliers`, `purchases`, `sales`, `inventory`

## 🎨 Tech (frontend)
- Tailwind CSS (CDN)
- Chart.js
- Vanilla JS + localStorage

Enjoy farming smarter 🌾
