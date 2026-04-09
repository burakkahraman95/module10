# ShopFake E-Commerce Application — Project Documentation

---

## 1. Project Overview

ShopFake is a simulated e-commerce web application developed using Python and Flask as part of a cloud computing course. The goal of the project was to demonstrate the ability to build, deploy, and manage a full-stack web application in a cloud environment (Codio). The application allows users to browse products, add items to a shopping cart, place orders, and view their order history. An admin panel is also included for managing all orders across users.

The project was developed iteratively across multiple modules, with new features added in each phase to reflect real-world software development practices.

---

## 2. Application Features

### 2.1 Product Listing
The home page displays all available products in a responsive 3-column grid layout. Each product card shows the product name, category, description, and price.

### 2.2 Category Filter
Users can filter products by category (Electronics, Accessories, Footwear, Kitchen, Sports) using filter buttons. Clicking a category hides all non-matching products instantly without a page reload.

### 2.3 Product Search *(Added in Module 9)*
A real-time search bar allows users to type keywords and filter products by name or description. The search works together with the category filter simultaneously.

### 2.4 Shopping Cart
Users can add products to their cart, view cart contents with subtotals, remove individual items, or clear the entire cart. The cart is stored in the Flask session.

### 2.5 Order Management *(Added in Module 6)*
Users can place orders from the cart. Placed orders are saved to a PostgreSQL database and can be viewed on the "My Orders" page. Each order shows the items, total price, date, and status.

### 2.6 Admin Panel
The `/admin/orders` route provides an admin view of all orders placed by all users. Admins can update the status of each order (Pending → Processing → Shipped → Delivered).

### 2.7 Promotional Banner
A colorful banner on the home page displays a seasonal promotion message to simulate real e-commerce marketing.

---

## 3. Challenges Encountered

### 3.1 Database Connectivity
Connecting Flask to PostgreSQL using `psycopg2` required careful configuration. The `psycopg2-binary` package had to be installed separately, and the database tables needed to be created on first run using `create_tables()`.

**Resolution:** Added `create_tables()` call at application startup to auto-initialize the database schema.

### 3.2 Session Management
Flask sessions are cookie-based and have size limits. Storing large cart objects in the session caused issues when many items were added.

**Resolution:** Stored only product IDs and quantities in the session (not full product objects), keeping session data minimal.

### 3.3 Port Configuration
Codio requires apps to run on port 3000 for the preview to work, while the default Flask port is 5000. This caused confusion during testing.

**Resolution:** Updated `app.run()` to use the correct port for each environment.

### 3.4 Template Rendering
Flask's `render_template()` requires HTML files to be inside a `templates/` folder. Placing files in the wrong directory caused 500 errors.

**Resolution:** Organized all HTML files under `ecommerce_app/templates/`.

### 3.5 Indentation Errors on Codio
Copy-pasting code into the Codio editor sometimes introduced unexpected indentation at the start of files.

**Resolution:** Used the terminal command `cat > app.py << 'EOF'` to write files directly without editor formatting issues.

---

## 4. System Configuration

### 4.1 Architecture Overview

```
┌─────────────────────────────────────────────┐
│                  Browser                    │
│         (Chrome / Firefox / Safari)         │
└──────────────────┬──────────────────────────┘
                   │ HTTP Request
                   ▼
┌─────────────────────────────────────────────┐
│            Flask Web Server                 │
│   app.py — Routes, Sessions, Templates      │
├─────────────────────────────────────────────┤
│  Templates (Jinja2 HTML)                    │
│  index.html / cart.html / orders.html       │
├─────────────────────────────────────────────┤
│  database.py — psycopg2                     │
│  Order storage and retrieval                │
└──────────────────┬──────────────────────────┘
                   │ SQL Queries
                   ▼
┌─────────────────────────────────────────────┐
│           PostgreSQL Database               │
│         orders / order_items tables         │
└─────────────────────────────────────────────┘
```

### 4.2 Tools and Frameworks

| Component | Technology |
|-----------|-----------|
| Backend | Python 3.11, Flask |
| Frontend | HTML5, CSS3, JavaScript |
| Database | PostgreSQL + psycopg2-binary |
| Templating | Jinja2 |
| Containerization | Docker |
| Development Environment | Codio, Replit |
| Version Control | Git, GitHub |

### 4.3 Docker Configuration

A `Dockerfile` is included to allow the application to be containerized and deployed to any Docker-compatible environment.

### 4.4 Dependencies

```
flask
psycopg2-binary
```

---

## 5. Testing and Debugging

### 5.1 Testing Methodology

Testing was performed manually by navigating through the application as an end user. Each feature was tested individually and then in combination with other features.

### 5.2 Features Tested

| Feature | Test | Result |
|---------|------|--------|
| Product listing | Loaded home page, verified all 6 products displayed | Pass |
| Category filter | Clicked each category button, checked correct products shown | Pass |
| Product search | Typed "headphones", "yoga", "leather" in search bar | Pass |
| Add to cart | Added multiple products, verified cart count in header | Pass |
| Remove from cart | Removed individual items from cart | Pass |
| Place order | Added items, placed order, verified order saved | Pass |
| My Orders page | Checked order history displays correctly | Pass |
| Admin panel | Verified all orders appear in admin view | Pass |
| Status update | Changed order status from Pending to Shipped | Pass |

### 5.3 Browser Testing

- **Google Chrome:** Fully functional, all features work
- **Firefox:** Fully functional, no issues observed
- **Safari:** Layout renders correctly, all features work

### 5.4 Responsive Design

The application was tested at multiple viewport sizes:
- Desktop (1280px+): 3-column product grid — optimal
- Tablet (768px): Grid adjusts, readable layout
- Mobile (375px): Single column, functional but not fully optimized

### 5.5 Issues Found and Fixed

- **IndentationError on Codio:** Fixed by using terminal-based file writing
- **Cart total rounding:** Used Python `"%.2f"|format` filter in Jinja2 to ensure consistent 2-decimal display
- **Empty cart checkout:** Added a redirect guard — if cart is empty, order placement is blocked

---

*Documentation prepared for Module 10 Final Submission — ShopFake E-Commerce Project*
