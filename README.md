# Home-Cook-Food-Platform
A web platform that connects home chefs with people who want fresh, homemade meals. Chefs list their dishes, customers browse and order, and everyone enjoys food that tastes like home.

##  Overview

Many people miss home-style food, especially students, working professionals, and people living away from family. At the same time, many home cooks have no easy way to turn their skills into income. HomeCooked bridges this gap with a simple marketplace for homemade meals.

##  Features

**For Customers**
- Sign up / log in
- Browse home chefs and dishes by cuisine, price, and location
- Search and filter meals
- Add to cart and place orders
- Track order status
- Rate and review chefs

**For Home Chefs**
- Create a chef profile
- Add, edit, and remove dishes with photos and prices
- Manage incoming orders
- Set availability and delivery/pickup options

**For Admin**
- Approve chef registrations
- Manage users, orders, and reviews

##  Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Python, Flask, REST API |
| Database | SQLite |
| Auth | JWT |
| Version Control | Git & GitHub |

##  Project Structure

```
homecooked/
├── backend/
│   ├── app.py
│   ├── models.py
│   ├── routes/
│   ├── requirements.txt
│   └── database.db
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.jsx
│   ├── package.json
│   └── vite.config.js
└── README.md
```

##  Getting Started

### Prerequisites
- Node.js (v18+)
- Python (v3.9+)
- Git

### 1. Clone the repository
```bash
git clone https://github.com/Akanshaku/homecooked.git
cd homecooked
```

### 2. Run the backend
```bash
cd backend
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux
pip install -r requirements.txt
python app.py
```
Backend runs at `http://localhost:5000`

### 3. Run the frontend
```bash
cd frontend
npm install
npm run dev
```
Frontend runs at `http://localhost:5173`

##  API Endpoints (Sample)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a user or chef |
| POST | `/api/auth/login` | Log in |
| GET | `/api/dishes` | List all dishes |
| POST | `/api/dishes` | Add a dish (chef only) |
| POST | `/api/orders` | Place an order |
| GET | `/api/orders/:id` | Get order status |

##  Roadmap

-  User and chef authentication
-  Dish listing and search
-  Cart and order flow
-  Online payments
-  Reviews and ratings
-  Live order tracking
-  Mobile-friendly PWA

##  Contributing

1. Fork the repo
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push: `git push origin feature/your-feature`
5. Open a Pull Request
