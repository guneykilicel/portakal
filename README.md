# portakal

A food ordering web application built on the **PERN stack** (PostgreSQL, Express, React, Node.js). The user interface is in Turkish.

![Restaurant listing](client/public/for/forReadme/dashboard.png)

## Features

- Registration and login with **JSON Web Token** authentication
- Passwords hashed with **bcrypt**
- Restaurant listing filtered by the user's address (province, district, neighbourhood)
- Restaurant detail pages with products and a shopping cart
- Ordering, ratings and reviews
- Admin pages to add and update restaurants

## Database Highlights

Part of the business logic lives in PostgreSQL:

- **Triggers** keep each restaurant's order count and review count up to date.
- A **stored procedure** lists restaurants for a given address.
- **SQL functions** handle restaurant search and discount calculation.

### ER Diagrams

![ER diagram 1](client/public/for/forReadme/er1.png)
![ER diagram 2](client/public/for/forReadme/er2.png)

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Front end | React, React Router, Axios, Tailwind CSS |
| Back end | Node.js, Express, jsonwebtoken, bcrypt |
| Database | PostgreSQL (`pg`) |

## Screenshots

| Login | Restaurant detail |
| --- | --- |
| ![Login](client/public/for/forReadme/login.png) | ![Restaurant detail](client/public/for/forReadme/restaurantDetailPage.png) |

| Products and cart | Cart |
| --- | --- |
| ![Products and cart](client/public/for/forReadme/restaurantDetailPageAndCartAndProducts.png) | ![Cart](client/public/for/forReadme/cart.png) |

| Order | Reviews |
| --- | --- |
| ![Order](client/public/for/forReadme/order.png) | ![Reviews](client/public/for/forReadme/reviews2.png) |

## Getting Started

### Prerequisites

- Node.js and npm
- PostgreSQL

### Database

Create a database named `portakal`. The schema, functions, stored procedure and triggers are in `server/datornek.sql`; run the statements in order, as the file also contains section notes.

### Server

```bash
cd server
npm install
node server.js
```

Set your PostgreSQL credentials in `server/db.js` and define `jwtSecret` in `server/.env`. The API listens on port `5000`.

### Client

```bash
cd client
npm install
npm start
```
