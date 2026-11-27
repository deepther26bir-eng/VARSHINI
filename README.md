# PageTurner Books — online bookstore (HTML, CSS, JavaScript)

A simple, responsive, multi-page bookstore front end. No build step, no frameworks, no
dependencies. Everything runs in the browser.

## Run it

**Easiest:** unzip the folder and double-click `index.html`.

**Or with a local server** (recommended, behaves like a real site):

```bash
cd bookstore
python3 -m http.server 8000
# open http://localhost:8000
```

## What's included

| Page | File | Script | What it does |
|------|------|--------|--------------|
| Home | `index.html` | `js/home.js` | Hero, categories, bestsellers, new arrivals, promo |
| Catalogue | `books.html` | `js/books.js` | Search, category / price / rating filters, sorting, pagination, shareable URLs |
| Book details | `book.html?id=…` | `js/book.js` | Details, quantity, add to cart, buy now, wishlist, reviews, related books |
| Cart | `cart.html` | `js/cart.js` | Change quantity, remove items, coupon codes, free-shipping progress, totals |
| Checkout | `checkout.html` | `js/checkout.js` | Shipping + payment validation, order creation, confirmation |
| Login / Register | `login.html` | `js/auth.js` | Create account, sign in, redirect back to where you came from |
| My account | `account.html` | `js/account.js` | Order history, wishlist, edit profile, change password, log out |
| About | `about.html` | — | Store story and values |
| Contact | `contact.html` | `js/contact.js` | Validated contact form and FAQ |

Shared code used by every page:

| File | Purpose |
|------|---------|
| `js/data.js` | Store settings (currency, tax, shipping, coupons) and the book catalogue |
| `js/app.js` | Header/footer, cart, wishlist, accounts, toasts, validation, book-card renderer |
| `css/style.css` | All styling (variables at the top make re-theming easy) |

## Folder structure

```
bookstore/
├── index.html  books.html  book.html  cart.html  checkout.html
├── login.html  account.html  about.html  contact.html
├── css/
│   └── style.css
├── js/
│   ├── data.js  app.js
│   ├── home.js  books.js  book.js  cart.js  checkout.js
│   └── auth.js  account.js  contact.js
└── README.md
```

## Try it out

- **Coupons:** `WELCOME10` (10% off) and `READMORE15` (15% off)
- **Free shipping:** orders over $35 after discounts, otherwise $4.99 flat
- **Test card at checkout:** `4242 4242 4242 4242`, any future expiry (e.g. `12/30`), any 3-digit CVV
- Create an account to see your orders and wishlist on the account page

## Customise

- **Books, prices, tax, shipping, coupons, currency:** edit `js/data.js`
- **Colours and fonts:** change the CSS variables at the top of `css/style.css`
- **Store name / contact details:** `js/data.js`, `js/app.js` (header/footer) and `contact.html`
- **Book covers** are generated with CSS from each book's `colors`. To use real images, add an
  `image` field to the books and change `coverHTML()` in `js/app.js`.

## Important: this is a front-end demo

There is no back end. Accounts, carts, wishlists, reviews and orders are saved in the browser's
`localStorage`, so they stay on the device and clear if site data is cleared. Passwords are hashed
in the browser for the demo, and card details are validated but never stored or sent anywhere.

To take it live you would add a server and database for products, users and orders, secure
authentication, and a payment provider such as Stripe or Razorpay.
