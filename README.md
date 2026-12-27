# CrumbCraft — Premium AI-Powered Artisan Bakery

**Tagline:** *Freshly Baked. Beautifully Crafted. Unforgettable.*

CrumbCraft is a full-stack e-commerce bakery platform built with **React + Tailwind CSS + Framer Motion** on the frontend and **Python FastAPI + SQLAlchemy (MySQL-ready)** on the backend.

## Key Features

- **Editorial Brand Experience:** Warm cream, cocoa brown, and caramel palette with `Playfair Display` + `Plus Jakarta Sans` typography and bespoke bakery photography.
- **AI Cake Designer (`/cake-designer`):** Interactive tier/size, sponge flavor, frosting, color palette, custom piped calligraphy, theme, reference image upload, live cake silhouette preview, and instant pricing.
- **AI Pastry Sommelier Chatbot:** Floating assistant grounded strictly in verified database product records, ingredients, declared allergens, budgets, and occasions.
- **Personalized Recommendations:** Ranked by customer order history, taste preferences, categories, and budget.
- **Full E-Commerce & Razorpay Integration:** Search & multi-filter catalog, wishlist, custom cake messages, coupon codes (`CRUMB15`, `WELCOME10`, `FESTIVE250`), saved addresses, and server-side HMAC-SHA256 Razorpay payment verification.
- **Live Freshness Tracker (`/track-order`):** Real-time 6-stage tracking (`Placed` → `Baking` → `Preparing` → `Ready for Pickup` → `Out for Delivery` → `Delivered`).
- **Admin Studio (`/admin`):** Sales & 7-day revenue analytics, bestselling products, order freshness stage management, product availability toggles (unavailable items cannot be ordered), ingredient stock & expiry alerts, daily production & wastage logging, customer directory, and coupon management.

---

## Local Setup

### 1. Backend (FastAPI)

```bash
cd backend
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

#### Switching to MySQL
In `backend/.env`, set `DATABASE_URL` to your MySQL 8+ instance:
```env
DATABASE_URL=mysql+pymysql://crumbcraft_user:strong_password@localhost:3306/crumbcraft_db
```
Create the database first in MySQL (`CREATE DATABASE crumbcraft_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`). FastAPI will automatically create all tables and seed initial products, coupons, ingredients, and demo accounts on startup.

### 2. Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

Visit **http://localhost:5173** (API requests to `/api` and `/uploads` proxy to `http://127.0.0.1:8000`).

---

## Demo Accounts

- **Admin:** `admin@crumbcraft.in` / `Admin@123`
- **Customer:** `priya@example.com` / `Customer@123`
- **Sample Coupons:** `CRUMB15` (15% off ₹999+), `WELCOME10` (10% off ₹499+), `FESTIVE250` (₹250 off ₹1,500+)
- **Sample Tracker Orders:** `CC-10482`, `CC-10480`, `CC-10479`

