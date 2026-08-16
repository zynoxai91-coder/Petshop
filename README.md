# PawsPoint — Pet Shop Demo

A frontend-only Next.js demo storefront for a local pet shop. Customers
browse products, build a cart (persisted in `localStorage`), fill in
delivery details at checkout, and place their order by sending a
pre-filled message on WhatsApp. There is no backend, database, or
payment gateway — every order is confirmed manually by the shop owner
in WhatsApp.

## 1. Install dependencies

You'll need [Node.js](https://nodejs.org) 18.17 or newer installed.

```bash
npm install
```

## 2. Run the project locally

```bash
npm run dev
```

Then open **http://localhost:3000** in your browser. The app reloads
automatically as you edit files.

To build and run a production version instead:

```bash
npm run build
npm start
```

## 3. Where to change the pet shop name

Open **`lib/config.js`** and edit the `name` field (plus `tagline`,
`phoneDisplay`, `email`, `address`, `hours`, and `social` links while
you're there):

```js
export const SHOP_CONFIG = {
  name: 'PawsPoint',
  tagline: 'Everything Your Pet Needs',
  ...
};
```

## 4. Where to change the WhatsApp number

Also in **`lib/config.js`**, update `whatsappNumber`. It must be the
country code followed by the number, with no `+`, spaces, or dashes:

```js
whatsappNumber: '919999999999', // country code + number, digits only
```

This single constant drives every "Order on WhatsApp" link and button
across the site.

## 5. Where to change products and prices

Open **`lib/products.js`**. Each entry in the `PRODUCTS` array is a
plain object — edit, add, or remove products freely:

```js
{
  id: 'royal-canin-dog-food',   // used in the product URL, keep it unique & url-safe
  name: 'Royal Canin Dog Food',
  category: 'dog',              // must match an id in CATEGORIES
  price: 1200,
  emoji: '🐕',                  // used for the placeholder artwork
  description: '...',
  unit: '3 kg bag',
  inStock: true,
  tag: 'Bestseller',            // optional badge, omit if not needed
}
```

Categories live in the `CATEGORIES` array at the top of the same file.
The demo currently uses an illustrated emoji placeholder instead of
real photography — see `components/ProductImage.js` if you want to
swap in real product photos later (e.g. add an `image` URL field and
render an `<Image>` there instead).

The delivery fee and currency symbol are in `lib/config.js`
(`deliveryFee`, `currencySymbol`).

## 6. Deploying to Vercel

1. Push this project to a GitHub (or GitLab/Bitbucket) repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the
   repository.
3. Vercel will auto-detect Next.js — leave the default build settings
   as they are.
4. Click **Deploy**. No environment variables are required since this
   is a frontend-only project.
5. Once live, double-check `lib/config.js` has the real business
   WhatsApp number before sharing the link with customers.

## Project structure

```
app/                  Pages (Next.js App Router)
  page.js             Home
  products/page.js    Product catalogue
  products/[id]/      Product detail
  cart/page.js        Cart
  checkout/page.js    Checkout
components/           Reusable UI components
context/              Cart & toast state (React context + localStorage)
lib/
  config.js           Shop name & WhatsApp number
  products.js          Product & category data
  whatsapp.js          WhatsApp message builder
```

## Notes

- The cart is stored in the browser's `localStorage`, so it survives
  page refreshes and persists per-device until cleared.
- Clicking "Order on WhatsApp" opens WhatsApp with the message
  pre-filled — the customer still needs to press **Send** inside
  WhatsApp to actually place the order. Nothing is submitted
  automatically.
- No Supabase, Firebase, database, authentication, or payment gateway
  is used anywhere in this project, per the brief.
