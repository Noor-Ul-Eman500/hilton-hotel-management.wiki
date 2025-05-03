
## 🧾 Customers Table
```sql
CREATE TABLE customers (
    id NUMBER PRIMARY KEY,
    name VARCHAR2(100),
    email VARCHAR2(100),
    phone VARCHAR2(15),
    room_no NUMBER,
    check_in DATE,
    check_out DATE
);
🛏️ Rooms Table
sql
CREATE TABLE rooms (
    room_no NUMBER PRIMARY KEY,
    type VARCHAR2(50),
    is_available VARCHAR2(3)  -- 'Yes' or 'No'
);
📝 Reviews Table
sql
CREATE TABLE reviews (
    id NUMBER PRIMARY KEY,
    customer_email VARCHAR2(100),
    review_text VARCHAR2(500)
);
### 6. `Future Improvements`
```markdown
# Future Improvements

Here are some ideas for future upgrades:

- 🌐 GUI or Web Version using Flask
- 🧾 Auto Invoice Generator (PDF)
- 🔐 Role-based Admin Login
- 🗓️ Add Booking History View
- 📊 Analytics Dashboard (most booked room, top reviews)
- 📦 Docker Setup for Deployment