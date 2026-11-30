# Yumika's Atelier — easy pattern updates 💜

## Your website files
- `index.html` = the website design
- `patterns.json` = the pattern list shown on the website
- `images/` = put your pattern photos here
- `patterns/` = put your crochet PDF files here

## How to add a pattern
1. Upload your pattern photo into `images/` (example: `bunny-keychain.jpg`).
2. Upload your finished PDF into `patterns/` (example: `bunny-keychain.pdf`).
3. Open `patterns.json` on GitHub and click the pencil (Edit) button.
4. Add a new object inside the square brackets, separating it from the previous object with a comma.
5. Fill in these fields:
   - `title`: pattern name
   - `description`: short description
   - `type`: exactly `free` or `paid`
   - `emoji`: fallback icon, e.g. `🐰`
   - `image`: image path, e.g. `images/bunny-keychain.jpg`
   - `pdf`: PDF path for a free download, e.g. `patterns/bunny-keychain.pdf`
   - `price`: display text, e.g. `€4.50` (display only; it does not charge customers)
6. Click **Commit changes**. Cloudflare will update the live website automatically.

## Example pattern entry
Copy this object into the array in `patterns.json` (remember a comma between entries):
```json
{
  "title": "My New Pattern",
  "description": "A cute little crochet project.",
  "type": "free",
  "emoji": "🐻",
  "image": "images/my-new-pattern.jpg",
  "pdf": "patterns/my-new-pattern.pdf",
  "price": ""
}
```

## Important
- Use `type: "free"` for free patterns and `type: "paid"` for paid patterns.
- Paid cards currently show a coming-soon button. The displayed price is only text; it does not collect payment. We'll connect Stripe checkout and secure PDF delivery separately before selling.
- Do not upload Stripe secret keys to this public GitHub repository.
- Keep filenames simple: lowercase letters, numbers and hyphens.
