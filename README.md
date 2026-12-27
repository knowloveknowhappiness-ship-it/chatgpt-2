# ChatGPT² — Number Upgrade

A self-contained static website. Open `index.html` in Chrome or Edge to run it locally. No server, build step, API key, or external assets are required.

## Number Lab additions

- Reads and spells out large numbers through vigintillion, plus googol and centillion.
- Explains googol, googolplex, named scales, π, e, infinity, prime numbers, and the Fibonacci sequence.
- Exact integer arithmetic with large values (up to the built-in calculation size limit).
- Counts digits and zeroes, checks parity and primality, and finds prime factors for numbers up to 1 trillion.
- Try `number help` inside the chatbot for example commands.

## Existing features

- Local browser memory and task list
- Chess with move grading, Battleships, and Tic-Tac-Toe
- Counting mode with batches of 500 (counting mode retains its 1-trillion limit)
- Villain mode

## Publish with GitHub Pages

1. Create a public GitHub repository.
2. Upload `index.html`, `.nojekyll`, and this `README.md` to its root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, branch `main`, folder `/(root)`, and save.
5. GitHub Pages will show the public site URL in the Pages settings.

## Privacy and limits

- The chatbot is offline and rule-based, not a hosted large language model.
- Memories and count progress are stored in the current browser's local storage; they do not sync across devices.
- The site sends no conversation data to a server.
- Primality and factorization checks are intentionally limited to 1 trillion to keep the browser responsive.
- A public site can be viewed by anyone. Do not put private information in the site or repository.
