# 🧩 Inventory System – Backend

### 📘 Overview
This is the backend part of my **Inventory Management System**.  
It’s built using **Node.js**, **Express.js**, and **MySQL** with **Sequelize ORM** to handle all database operations smoothly.

The backend provides all the main APIs — for managing users, categories, products, bulk uploads, and report generation.  
It also supports pagination, sorting, and search for better performance on large datasets.

---

### ⚙️ Tech Stack
- Node.js & Express.js  
- MySQL with Sequelize ORM  
- Multer (for file uploads)  
- ExcelJS (for generating reports)  
- Bcrypt (for encrypting passwords)  
- CORS and Dotenv for configuration  

---

### 🚀 How to Run  

1. **Install dependencies**
```bash
npm install
```

2. **Create `.env` file**
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=yourpassword
DB_NAME=inventorydb
DB_DIALECT=mysql
PORT=8080
```

3. **Start MySQL** and create the database:
```sql
CREATE DATABASE inventorydb;
```

4. **Run the server**
```bash
npx nodemon index.js
```
You should see:
```
Server started on port 8080
DB connected
DB synced
```

---

### 🧠 API Endpoints  

| Method | Route | Description |
|--------|--------|-------------|
| GET | /users | List all users |
| POST | /users | Create a new user |
| PUT | /users/:id | Update user |
| DELETE | /users/:id | Delete user |
| GET | /categories | List categories |
| POST | /categories | Add category |
| PUT | /categories/:id | Update category |
| DELETE | /categories/:id | Delete category |
| GET | /products | List products (pagination/search/sort) |
| POST | /products | Add product |
| PUT | /products/:id | Update product |
| DELETE | /products/:id | Delete product |
| POST | /products/upload | Bulk product upload (CSV/XLSX) |
| GET | /products/report | Download Excel report |

---

### 🧪 Testing  
You can test all APIs using the included **Postman collection**:  
`InventorySystem.postman_collection.json`

---

### ✅ Sample Data  
- Users: `admin@example.com / 123456`  
- Categories: Electronics, Furniture, Appliances  
- Products: iPhone 15, Samsung TV, Wooden Table  

---

### ✍️ Author  
**Hitesh Dureja**  
📅 *November 19, 2025*
