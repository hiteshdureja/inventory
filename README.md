# Assignment Submission Document

**Name:** Hitesh Dureja  
**Date:** November 19, 2025  
**Project Title:** Inventory Management System  
**Tech Stack:** Node.js, Express.js, Next.js, MySQL, Sequelize ORM

## Overview

This project is a full-stack Inventory Management System built using Node.js for the backend, Next.js for the frontend, and MySQL as the database. It’s designed to manage users, categories, and products, and also includes bulk product uploads and report generation features.

The idea was to create something that feels like a mini enterprise-grade system — where admins can handle everything from adding new categories to uploading hundreds of products at once.

## Features Implemented

### 1. User Management
- Create, update, and delete users.
- Passwords are stored securely using encryption (bcrypt).
- Managed through the `/users` page.

### 2. Category Management
- Add, update, and delete categories.
- Each category has a unique auto-generated ID.
- Managed through the `/categories` page.

### 3. Product Management
- CRUD operations for products.
- Every product must belong to a category.
- Supports image field and unique ID.
- Managed through the `/products` page.

### 4. Bulk Upload
- Supports uploading large product datasets in CSV or XLSX format.
- Uses `multer` for file upload and `xlsx` for parsing data.
- Handles large uploads without timing out.

### 5. Report Generation
- Exports complete product data into an Excel report.
- Uses server-side libraries for fast, non-blocking file creation.

## Product List API Functionalities

- **Pagination:** Implemented on the backend using Sequelize `limit` and `offset`.  
- **Sorting:** Sorts products by price (ascending or descending).  
- **Search:** Search by product name or category name.

## Database Design

**User Table**
- id (INT, PK, Auto Increment)  
- email (VARCHAR, unique)  
- password (VARCHAR, encrypted)

**Category Table**
- id (INT, PK, Auto Increment)  
- name (VARCHAR)  
- uniqueId (UUID, auto-generated)

**Product Table**
- id (INT, PK, Auto Increment)  
- name (VARCHAR)  
- price (DECIMAL)  
- image (VARCHAR)  
- uniqueId (UUID, auto-generated)  
- categoryId (INT, FK -> Category.id)

## Tools & Libraries Used

**Backend:** Node.js, Express.js, Sequelize, MySQL, Bcrypt, Multer, Excel libraries, Dotenv, CORS.  
**Frontend:** Next.js, Tailwind CSS, Axios, FileSaver.

## Project Structure

```
inventory/
├── inventory-system/         # Backend
│   ├── index.js
│   ├── config/db.js
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── uploads/
└── inventory-frontend/       # Frontend
    ├── app/
    │   ├── page.js           # Home + Portfolio
    │   ├── products/page.js  # Product CRUD
    │   ├── categories/page.js# Category CRUD
    │   └── users/page.js     # User CRUD
    ├── utils/api.js
    ├── package.json
    └── tailwind.config.js
```

## Postman Collection

A Postman collection (`InventorySystem.postman_collection.json`) is included in the submission ZIP. It covers:

- `/users` → GET, POST, PUT, DELETE  
- `/categories` → GET, POST, PUT, DELETE  
- `/products` → GET (pagination/search/sort), POST, PUT, DELETE  
- `/products/upload` → POST (file upload)  
- `/products/report` → GET (report download)

## How to Run

**Backend**
```bash
cd inventory-system
npm install
node seed.js    # optional, adds sample data
npx nodemon index.js
```
Server runs on: http://localhost:8080

**Frontend**
```bash
cd ../inventory-frontend
npm install
npm run dev
```
Frontend runs on: http://localhost:3000

**Submitted by:** Hitesh Dureja
**Date:** November 19, 2025
