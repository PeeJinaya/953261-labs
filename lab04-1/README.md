# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Kritsadakon Chinaya_ |
| **Nickname** | _Pee_ |
| **Student ID** | _692115002_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|GET /api/hello|200, hello message|
|DELETE /api/orders/1|204, deletes an order; 404 if not found|
|GET /api/yoghurt|404, unknown API route|
| `GET /api/shop` | 200, the shop |
| _add one row for each of your routes_ | |

## Screenshot

![My Kad Café order page](screenshot.png)

## What I learned today

Why are your orders gone after a restart?_
-400 means server could not understand your request but 404 means server understood your request but specific resource or webpage does not exist.

## AI-use statement

Yes, I use Gemini to explain me to fix an error.
