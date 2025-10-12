# fs-exp-5.1

Simple Node.js + Express + MongoDB CRUD API for products.

## Files
- `server.js` - Main server file with CRUD endpoints (`/products`)
- `package.json` - npm configuration
- `.gitignore` - ignores node_modules and .env

## Setup (local)
1. Install dependencies:
```bash
npm install
```
2. Make sure MongoDB is running locally (default URI used: `mongodb://localhost:27017/productdb`)
3. Start the server:
```bash
npm start
```
4. API endpoints:
- `GET /products` - list all products
- `POST /products` - create a product (JSON body: { "name": "...", "price": 123, "category": "..." })
- `PUT /products/:id` - update product by id
- `DELETE /products/:id` - delete product by id

## Notes
- Change MongoDB URI in `server.js` or use an env var if needed.
- This project is intended for learning/demo purposes.
