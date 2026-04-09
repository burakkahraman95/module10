# ShopFake E-Commerce Application
## Final Project Presentation

---

## Slide 1: Project Overview

**ShopFake** is a cloud-hosted e-commerce web application built with Python and Flask.

### Goals
- Build a functional online store from scratch
- Deploy to a cloud environment (Codio)
- Add real features iteratively across modules

### Key Pages
- Home (product listing)
- Shopping Cart
- My Orders
- Admin Panel

---

## Slide 2: Core Features

### Features Built

| Feature | Description |
|---------|-------------|
| Product Listing | 6 products in a 3-column grid |
| Category Filter | Filter by Electronics, Kitchen, etc. |
| Product Search | Real-time keyword search |
| Shopping Cart | Add, remove, clear items |
| Order Management | Place and track orders |
| Admin Panel | View and update all orders |

---

## Slide 3: System Architecture

```
Browser
   │
   ▼
Flask Web Server (app.py)
   │
   ├── Jinja2 Templates (HTML)
   │
   └── database.py
          │
          ▼
      PostgreSQL
```

### Tech Stack
- **Backend:** Python 3.11, Flask
- **Frontend:** HTML5, CSS3, JavaScript
- **Database:** PostgreSQL (psycopg2)
- **DevOps:** Docker, GitHub

---

## Slide 4: Challenges & Solutions

### Challenge 1: Database Setup
psycopg2 not installed by default
**Fix:** `pip install psycopg2-binary` + auto `create_tables()` on startup

### Challenge 2: Port Configuration
Codio requires port 3000, Flask defaults to 5000
**Fix:** Updated `app.run(port=3000)` for Codio

### Challenge 3: Code Indentation Errors
Copy-paste into Codio editor added unexpected spaces
**Fix:** Used `cat > app.py << 'EOF'` in terminal

### Challenge 4: Session Size Limits
Storing full product objects in session caused issues
**Fix:** Stored only product IDs + quantities

---

## Slide 5: Testing & Results

### Testing Summary

- Tested all 9 features manually as an end user
- Verified on Chrome, Firefox, and Safari
- Tested on desktop, tablet, and mobile viewports

### Results
- All core features working correctly
- Order management saves and retrieves data accurately
- Search and category filter work simultaneously
- Admin panel correctly shows all orders

### Next Steps
- Add user authentication (login/signup)
- Deploy to a public cloud (AWS / Azure)
- Add payment processing (Stripe)
