# E-commerce API

E-commerce API: products, reviews, orders, image uploads and SSLCommerz payments. Express and MongoDB.

**Live:** https://ecommerce-server-pied-nine.vercel.app

## Features

- Authentication with JWT and bcrypt
- Products, categories, reviews and orders
- Image uploads to Cloudinary
- Online payment through SSLCommerz
- Email with Nodemailer
- Admin-only routes

## Tech stack

Node.js, Express, MongoDB (Mongoose), Cloudinary, SSLCommerz

## Run locally

```bash
git clone https://github.com/imamhossenbu/ecommerce-server.git
cd ecommerce-server
npm install
```

Create a `.env` file with your own values:

```env
PORT=
MONGO_URI=
JWT_SECRET=
FRONTEND_URL=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
EMAIL_USER=
EMAIL_PASS=
STORE_ID=
STORE_PASSWORD=
```

Then start it:

```bash
npm run dev
```

## API routes

`/api/auth`, `/api/payment`, `/api/reviews`, `/api/admin`, and other resources under `/api`.

## Related repositories

- [ecommerce-with-next](https://github.com/imamhossenbu/ecommerce-with-next): Seoul Mirage: Korean skincare store with an admin panel for products, orders and customers. Built with Next.js.
