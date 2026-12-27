<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="E-commerce API cover with a sample of its code">

# E-commerce API

**Products, reviews, orders, image uploads and payments for an online store**

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/Cloudinary-3448C5?style=flat-square&logo=cloudinary&logoColor=white" alt="Cloudinary">

<a href="https://ecommerce-server-pied-nine.vercel.app"><b>Live API</b></a> &nbsp;·&nbsp; <a href="https://github.com/imamhossenbu/ecommerce-with-next"><b>ecommerce-with-next</b></a>

</div>

---

## The app it powers

Screens from the Seoul Mirage store, which uses this API.

<table>
<tr>
<td width="50%"><img src="docs/images/screen-1.webp" alt="Bestsellers"><br><sub>Bestsellers</sub></td>
<td width="50%"><img src="docs/images/screen-2.webp" alt="Shop by category"><br><sub>Shop by category</sub></td>
</tr>
</table>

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
