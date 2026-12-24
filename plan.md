# E-Commerce Web App: Development Plan

A five-page shopping application built with React: browse products, inspect a product, manage a cart, and check out.

## 1. Pages: Purpose and Main Features

### 1.1 Home
- **Purpose:** Landing page that showcases the store and drives discovery.
- **Features:**
  - Hero banner with a featured promotion.
  - Featured or best-selling products section (reuses product cards).
  - Category shortcuts linking to the filtered product list.
  - Brief "about / value proposition" section.
- **State/data needed:** featured product list, category list.

### 1.2 Product List
- **Purpose:** Browse and find products.
- **Features:**
  - Grid of product cards (image, name, price, rating, "Add to Cart").
  - Category filter, price range filter, and search box.
  - Sort options (price low/high, name, rating).
  - Pagination or "load more".
  - Loading, empty, and error states.
- **State/data needed:** products (paginated), filters/sort in URL query params for shareable views.

### 1.3 Product View
- **Purpose:** Detailed information about a single product.
- **Features:**
  - Image gallery with thumbnails.
  - Name, price, description, rating, stock status.
  - Quantity selector and "Add to Cart".
  - Variant selection if applicable (size/color).
  - Related products section.
- **State/data needed:** single product (fetched by ID), current cart.

### 1.4 Cart
- **Purpose:** Review and manage the items before purchase.
- **Features:**
  - Line items with image, name, price, quantity stepper, remove button.
  - Subtotal, estimated tax/shipping, grand total.
  - Promo code input (optional).
  - "Proceed to Checkout" and "Continue Shopping" actions.
  - Empty-cart state with a call to action.
- **State/data needed:** cart items with quantities, derived totals.

### 1.5 Check Out
- **Purpose:** Collect delivery and payment details and place the order.
- **Features:**
  - Multi-step form: (1) Shipping address, (2) Payment details, (3) Review and confirm.
  - Order summary sidebar (reuses cart totals).
  - Confirmation page/state with order number after submission.
- **State/data needed:** cart, checkout form data, order result.

## 2. Reusable UI Components

| Component | Used by | Notes |
| --- | --- | --- |
| `Layout` (header + footer + outlet) | All pages | Contains nav and cart badge |
| `Navbar` | All pages | Links, search entry, cart badge with item count |
| `ProductCard` | Home, Product List, Product View (related) | Image, name, price, add-to-cart |
| `ProductGrid` | Home, Product List | Maps products to cards |
| `QuantityStepper` | Product View, Cart | +/- quantity control |
| `AddToCartButton` | Product Card, Product View | Handles out-of-stock state |
| `CartSummary` (totals) | Cart, Checkout | Subtotal, tax, shipping, total |
| `CartItemRow` | Cart | Quantity + remove controls |
| `FilterBar` | Product List | Category, price, sort, search |
| `Pagination` | Product List | Page navigation |
| `FormInput` / `Select` | Checkout | Label + validation message wrapper |
| `StepIndicator` | Checkout | Progress across checkout steps |
| `Button` | Everywhere | Variants: primary, secondary, ghost, destructive |
| `Loading` / `Skeleton` | Data pages | Loading placeholders |
| `ErrorMessage` | Data pages | Retry affordance |
| `EmptyState` | Product List, Cart | Message + action |
| `Badge` | Cards, Navbar | Stock, discount, cart count |

## 3. Navigation and User Flow

```mermaid
flowchart TD
  home["Home"] -->|Category shortcut / featured item| list["Product List"]
  home -->|Featured product| view["Product View"]
  list -->|Click product card| view
  view -->|Add to cart| cart["Cart"]
  view -->|Continue browsing| list
  cart -->|Edit quantities / remove| cart
  cart -->|Continue shopping| list
  cart -->|Proceed to checkout| checkout["Check Out"]
  checkout -->|Place order| confirm["Order Confirmation state"]
  confirm -->|Continue shopping| home
```

- Use **React Router** with paths: `/`, `/products`, `/products/:id`, `/cart`, `/checkout`.
- Product List keeps filters in query params (`/products?category=x&sort=price-asc`) so views are shareable and back-navigation preserves state.
- The cart badge in the navbar is visible on every page and links to `/cart`.
- Checkout is guarded: if the cart is empty, redirect to `/cart`. After a successful order, the cart is cleared.
- Route guard also applies to `/products/:id` fetch failures (show a "not found" state).

## 4. Functional Requirements and Validations

### Cart logic
- Adding an existing item increments its quantity (respecting stock limits).
- Quantity cannot go below 1 in the cart; removal is a separate action.
- Cart persists across reloads (localStorage or a backend session).
- Totals are derived, never stored: subtotal = Σ(price × qty), plus tax/shipping rules.

### Check Out form validations
- **Shipping:** full name (required, non-empty), email (required, valid format), phone (optional, digits if present), address line 1 (required), city (required), postal code (required, format per region), country (required select).
- **Payment:** card number (required, 13-19 digits, Luhn check), expiry (required, MM/YY, not in the past), CVC (required, 3-4 digits), name on card (required).
- **Review:** terms acceptance checkbox required before order placement.
- Validate on blur and on submit; disable the submit button while submitting; show inline error messages per field.
- On successful order: show confirmation with order number, clear the cart.

### Product List / View
- Graceful loading and error states with retry.
- Out-of-stock products: "Add to Cart" disabled with a badge.
- Search debounced (e.g., 300 ms) to avoid excessive filtering.

## 5. Suggested Project Folder Structure

```text
src/
  main.jsx              # entry, router + providers
  App.jsx               # layout wrapper and route definitions
  pages/
    Home.jsx
    ProductList.jsx
    ProductView.jsx
    Cart.jsx
    Checkout.jsx
  components/
    layout/             # Navbar, Footer, Layout
    product/            # ProductCard, ProductGrid, FilterBar, Pagination
    cart/               # CartItemRow, CartSummary, QuantityStepper
    checkout/           # StepIndicator, form field components
    ui/                 # Button, Badge, FormInput, EmptyState, ErrorMessage, Skeleton
  context/              # CartContext (or a store via Redux/Zustand)
  hooks/                # useCart, useProducts, useDebounce
  services/             # API client functions (products, orders)
  utils/                # money formatting, validation helpers
  styles/               # global styles / Tailwind entry
tests/                   # colocated or central test files
```

Keep pages thin: they fetch data and compose components; logic lives in hooks, context, and services.

## 6. Technologies

| Layer | Choice | Notes |
| --- | --- | --- |
| Language | JavaScript (or TypeScript if preferred) | TS adds safety for cart/order models |
| UI library | React 18+ | |
| Build tool | Vite | Fast dev server and build |
| Routing | React Router v6+ | |
| State | Context + useReducer for cart; Redux Toolkit or Zustand if the cart grows complex | |
| Data fetching | fetch/axios + custom hooks (or TanStack Query) | TanStack Query gives caching, retries, loading/error states for free |
| Forms | React Hook Form + Zod (or Formik + Yup) | Checkout validation |
| Styling | Tailwind CSS (or CSS Modules) | |
| Testing | Vitest + React Testing Library; Playwright for end-to-end | |
| Linting | ESLint + Prettier | |

## 7. Development and Testing Order

Build and verify in dependency order, so each stage is testable on its own.

1. **Project setup:** Vite scaffold, React Router with the five route shells, global layout (navbar/footer), linting and test tooling. *Test: all routes render, navigation works.*
2. **UI primitives:** Button, Badge, FormInput, EmptyState, ErrorMessage, Skeleton. *Test: component tests for variants and error display.*
3. **Product List:** mock API service, ProductCard/Grid, FilterBar, Pagination, loading/empty/error states. *Test: rendering with mocked data, filter and sort interactions.*
4. **Home:** featured products and categories reusing existing components. *Test: renders featured items, links navigate correctly.*
5. **Product View:** fetch-by-ID page, image gallery, quantity stepper, related products. *Test: renders a product, 404 handling.*
6. **Cart state + Cart page:** CartContext with add/increment/decrement/remove, localStorage persistence, CartSummary totals. *Test: unit tests for the cart reducer, integration tests for add-to-cart flows, persistence across reloads.*
7. **Checkout:** multi-step form with validation, order summary, submit flow, confirmation, cart clearing, empty-cart redirect. *Test: React Hook Form + Zod validation tests, E2E test of the full browse → cart → checkout journey.*
8. **Polish:** responsive layout, accessibility pass (labels, focus states, keyboard navigation), error boundaries. *Test: E2E suite, accessibility checks.*

Run the test suite at every stage; keep the app runnable and demoable after each numbered step.