# 🌱 EcoShop – Sustainable E-Commerce Platform

COMP-8347: Internet Applications and Distributed Systems  
University of Windsor 

---

## 🌍 Overview

EcoShop is a sustainable e-commerce platform designed to promote eco-conscious shopping by introducing an **EcoScore (1–100)** system that rates product sustainability.

The platform helps users make informed purchasing decisions while encouraging environmentally responsible consumer behavior.

---

## 🚀 Key Features

◦ Role-Based Access Control (Admin, Supervisor, Customer)  
◦ Product catalog with categories, search, and EcoScore ratings  
◦ Shopping cart and checkout system  
◦ Order tracking and management  
◦ Wishlist and product reviews  
◦ Email notifications (welcome, order updates, shipping)  
◦ AI chatbot for customer support (Claude API)  
◦ Responsive UI using Bootstrap 5 + Tailwind CSS  

---

## 🏗️ Project Setup

### 1. Project Initialization
◦ Created Django project: `ecoshop`  
◦ Developed apps: `accounts`, `products`, `orders`, `core`  
◦ Configured database, static files, and authentication settings  
◦ Implemented custom User model with RBAC  

---

### 2. Database Design
◦ Users, Products, Categories, Orders, Cart, Reviews, Wishlist  
◦ EcoScore system (1–100 sustainability rating)  
◦ Migrations applied using SQLite  

---

### 3. Authentication System
◦ User registration with email verification  
◦ Login/logout with session management  
◦ Password reset via email  
◦ Role-based access control (Admin / Supervisor / Customer)  

---

### 4. E-commerce Functionality
◦ Product browsing with filters and search  
◦ Cart management (add/update/remove items)  
◦ Checkout with shipping details  
◦ Order lifecycle tracking  
◦ Wishlist and reviews system  

---

### 5. Additional Features
◦ Gmail SMTP integration for email notifications  
◦ AI-powered chatbot using Claude API  
◦ Admin dashboard for product & user management  
◦ Fully responsive design for all devices  

---

## 💡 Motivation

EcoShop was built to address the gap between e-commerce and sustainability awareness.

Key goals:
◦ Encourage eco-friendly purchasing decisions  
◦ Provide transparent sustainability metrics (EcoScore)  
◦ Incentivize conscious consumer behavior  
◦ Improve accessibility to sustainable product information  

---

## 🧑‍🤝‍🧑 Team Roles

◦ **Frontend (UI/UX)** – Darshan  
◦ **Backend Development** – Amnisha  
◦ **Database Design & Models** – Vishwesh  
◦ **Testing & QA** – Krushil  
◦ **Documentation** – Harsh  

---

## 🖼️ Screenshots

◦ Home Page – Product discovery and categories  
<img width="940" height="508" alt="image" src="https://github.com/user-attachments/assets/93535126-bd20-41ff-ac34-ea6dac8ea1e8" />

◦ Product Catalog – EcoScore-based filtering
<img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/02c47eac-87a5-48b2-8f07-ad2716d23fd8" />

◦ Product Details – Reviews and sustainability info 
<img width="940" height="501" alt="image" src="https://github.com/user-attachments/assets/57a727cc-c25c-4d8c-bb44-4f2af97396e8" />

◦ Cart & Checkout – Purchase flow 
<img width="940" height="502" alt="image" src="https://github.com/user-attachments/assets/d50d38d2-8908-4fa9-a839-a0c6ece935b5" />
<img width="940" height="502" alt="image" src="https://github.com/user-attachments/assets/9b31bf76-cf16-4aaf-af51-76da4479d3b7" />


◦ User Dashboard – Orders and profile  
<img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/68f37055-e951-4078-86c3-dde3e573ccc7" />

◦ Admin Panel – Management system  
<img width="940" height="503" alt="image" src="https://github.com/user-attachments/assets/2a11e9ce-cd67-47a4-9e68-11eabbc76349" />

◦ AI Chatbot – Customer support assistant 
<img width="769" height="1083" alt="image" src="https://github.com/user-attachments/assets/3b66545c-d17a-4092-b68d-5c11092f6239" />


*(Screenshots available in project submission folder)*

---

## ⚙️ Tech Stack

◦ Backend: Django, Python  
◦ Frontend: HTML5, CSS3, JavaScript  
◦ UI: Bootstrap 5, Tailwind CSS  
◦ Database: SQLite (Dev), PostgreSQL (Prod)  
◦ AI: Claude API  
◦ Email: Gmail SMTP  

---

## 🔗 Links

GitHub Repository:  
https://github.com/codervishwesh/EcoShop  

---

## 💻 Local Setup

```bash
git clone https://github.com/codervishwesh/EcoShop.git
cd EcoShop
pip install -r requirements.txt
python manage.py migrate
python setup_database.py
python manage.py runserver
