# Vastra – AI-Powered E-commerce Website

A portfolio-ready MERN-style e-commerce project for fashion shopping.

## Features
- Responsive React storefront
- Product search and category filters
- Smart recommendation scoring based on category, tags and price proximity
- Cart with quantity controls and total
- JWT authentication API (register/login)
- Role-ready user model (`customer` / `admin`)
- Voice search using the browser Web Speech API
- Shopping assistant chatbot for basic product discovery
- Razorpay order endpoint scaffold (requires your own test keys)
- MongoDB support with automatic sample-data fallback for easy demo

## Tech Stack
React, Vite, Node.js, Express, MongoDB/Mongoose, JWT, bcryptjs

## Run locally

### 1. Server
```bash
cd server
npm install
copy .env.example .env
npm run dev
```

### 2. Client
Open another terminal:
```bash
cd client
npm install
npm run dev
```

Open the local URL shown by Vite.

## Environment variables
Copy `server/.env.example` to `server/.env`.

For a quick demo, the app works without MongoDB by using sample products. Authentication requires MongoDB.

## Important
Never commit real secret keys. Use Razorpay test credentials only while developing.

## Project Structure
- `client/` React frontend
- `server/` Express backend
- `server/data/products.js` sample catalog
