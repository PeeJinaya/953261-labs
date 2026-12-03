# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | _Kritsadakon Chinaya_ |
| **Nickname** | _Pee_ |
| **Student ID** | _692115002_ |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

![My Kad Café page](screenshot.png)

## What I learned today

`fetch` needs `await` twice because the first `await` waits for response headers from the server, while the second `await` waits for the response body stream to finish downloading and parsing.

## AI-use statement

Yes, I use ChatGPT to explain many errors.
