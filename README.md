# Webbshop – fullstack-applikation med React och Node.js

En webbshop byggd i grupp i kursen **Design av webbapplikationer** på Högskolan Dalarna. Användare kan bläddra bland produkter, se detaljer, lägga varor i varukorgen och betygsätta produkter. Produkter kan också skapas, redigeras och tas bort via ett formulär.

## Teknik

| Del | Teknik |
|---|---|
| Frontend | React, Vite, Bootstrap |
| Backend | Node.js, Express, REST-API |
| Databas | MySQL via Sequelize (ORM) |
| Test av API | Postman |

## Funktioner

- **Produkter:** lista, detaljsida, skapa, redigera och ta bort
- **Varukorg:** lägga till produkter, ändra antal och ta bort
- **Recensioner:** betygsätta produkter och visa betyg per produkt
- **Användare:** hantera användare och deras varukorg

## REST-API

| Resurs | Endpoints |
|---|---|
| `/products` | `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id` |
| `/cart` | `POST /addProduct`, `PUT /updateQuantity`, `GET /:userId`, `DELETE /removeProduct` |
| `/reviews` | `POST /`, `GET /product/:productId` |
| `/users` | `GET /`, `GET /:id`, `GET /:id/getCart`, `POST /`, `PUT /:id`, `DELETE /:id` |

## Datamodell

Fem tabeller: **Product**, **Cart**, **CartItem**, **Review** och **User**.

## Köra projektet

1. Skapa en MySQL-databas och fyll i användarnamn och lösenord i `GIK2QR-project/server/config/config.json`.
2. Starta backend:
   ```
   cd GIK2QR-project/server
   npm install
   npm start
   ```
3. Starta frontend:
   ```
   cd GIK2QR-project/client
   npm install
   npm run dev
   ```
