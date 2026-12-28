# Next Ecommerce

A full e-commerce web application built with **Next.js 16**, **React 19**, **Prisma**, **PostgreSQL (Neon)**, **Better Auth** and **Stripe**. It has a customer storefront, a Stripe checkout, account pages, and an admin dashboard.

**Live site:** [ecommerce-three-omega-39.vercel.app](https://ecommerce-three-omega-39.vercel.app)

![Next Ecommerce storefront](public/screenshots/home.webp)

*The storefront landing page of the live site.*

## Features

### Shopping
- **Catalog:** search and filter products by category and curated collections.
- **Cart:** a client-side cart built with Zustand, connected to checkout.
- **Wishlist:** saved to the database, with animated add and remove.
- **Stripe checkout:** Stripe Checkout and webhooks for payment confirmation.

### Accounts and auth
- **Better Auth:** email and password sign-in plus Google sign-in.
- **Roles:** shoppers (`USER`) and administrators (`ADMIN`).
- **Profile:** customers can change their details and see past orders.

### Admin dashboard
- Stat cards for settled revenue, completed sales, registered customers and stock.
- An animated SVG line chart of daily revenue for the last 7 days.
- Category progress bars and a table of recent transactions.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16.1 (App Router), React 19 |
| Database | PostgreSQL on Neon, Prisma Client 7.5 |
| Auth | Better Auth 1.5 |
| Payments | Stripe API and Elements |
| Images | Cloudinary (`next-cloudinary`) |
| Styling | Tailwind CSS v4, Framer Motion 12, lucide-react |
| State | Zustand 5 (persistent cart) |

## Getting started

### 1. Prerequisites

- [Node.js](https://nodejs.org) 18 or later
- A PostgreSQL database (for example Neon), a Stripe account, and a Cloudinary account

### 2. Environment

Create a `.env` file in the project root with these values:

```env
DATABASE_URL=postgresql://<user>:<password>@<host>/neondb?sslmode=require
DATABASE_URL_UNPOOLED=postgresql://<user>:<password>@<host>/neondb?sslmode=require
BETTER_AUTH_SECRET=your_auth_secret_key
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Stripe
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_KEY=pk_test_...

# Cloudinary
CLOUDINARY_URL=cloudinary://...
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name

# Admin setup
SETUP_SECRET=your_admin_setup_secret
```

### 3. Install and set up

```bash
npm install
npx prisma db push
```

### 4. Run it

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Making an admin user

To open the admin panel at `/admin`:

1. Sign up as a normal user in the store.
2. Promote your account with its email:

   ```bash
   npx tsx scripts/promote-admin.ts your-email@example.com
   ```

3. Sign out and sign in again so your session picks up the `ADMIN` role.

## Project structure

```
app/
  (admin)/            # Admin panel views and layout (/admin)
  (setup)/            # First-run setup routes
  (shop)/             # Storefront (cart, wishlist, home)
  api/                # Route handlers (admin stats, orders, wishlist, Stripe checkout)
  globals.css         # Theme variables and styles
  layout.tsx          # Root layout and providers
components/
  adminCom/           # Admin components (sidebar)
  nextHubCom/         # Storefront sections (hero, collections, newsletter)
  pagecomponents/     # Layout parts (nav, footer, account menu)
  ui/                 # shadcn/ui primitives
  uiComponents/       # Product card, SVG chart, transitions
hooks/                # Hooks and Zustand stores (cart, wishlist)
lib/                  # Prisma client, Stripe client, auth helpers
prisma/               # Database schema
scripts/              # Admin promotion and other tools
```

## Theme

Styles and color variables live in `app/globals.css`. The theme uses an indigo-violet primary color on a deep slate background in dark mode, and a soft white background in light mode. Framer Motion drives the chart line, wishlist animations and page transitions.

## License

MIT — see [LICENSE](./LICENSE).
