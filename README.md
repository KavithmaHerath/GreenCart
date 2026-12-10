# 🌍 GreenCart – Carbon-Aware E-Commerce Platform

<p align="center">
  <img src="./greencart.png" alt="GreenCart Application Preview" width="100%">
</p>
 
<p align="center">
  <strong>Shop Smart. Choose Green. Build a Sustainable Future.</strong>
</p>

<p align="center">   A full-stack carbon-aware e-commerce platform that promotes sustainable consumer behaviour through product-level carbon footprint information and eco-scores. </p>

---

## 📌 Overview

**GreenCart** is a full-stack carbon-aware e-commerce platform developed to encourage environmentally responsible online shopping.

The platform integrates product-level carbon footprint information and eco-score indicators into the shopping experience, allowing customers to understand the environmental impact of products before making purchasing decisions.

GreenCart provides a unified platform for customers, sellers, and administrators, combining traditional e-commerce functionalities with sustainability-focused features.

## ✨ Key Features

### 🛍️ Product Discovery

- Browse and search products.
- Filter and sort products.
- View detailed product information.

### 🌱 Carbon Footprint Tracking

- Display product-level carbon footprint information.
- View carbon impact in kg CO₂.
- Display eco-scores for products.

### ♻️ Eco-Score & Sustainability Insights

- Generate eco-scores based on carbon footprint information.
- Classify product sustainability using eco-score categories (A+ to D).
- Help customers understand environmental impact through visual indicators.
- Encourage more environmentally conscious product selection.

### ⚖️ Product Comparison

- Compare products based on environmental impact.
- Identify lower-carbon alternatives.
- Support sustainable purchasing decisions.

### 👤 Customer Dashboard

- Manage customer profiles.
- View orders and order history.
- Manage shopping cart and wishlist.
- Track environmental impact.

### 🏪 Seller Dashboard

- Add, update, and manage products.
- Maintain product carbon-related information.
- Manage stock and orders.
- Monitor sales information.

### 🔐 Authentication and Security

- User registration and login.
- JWT-based authentication.
- Role-based access control.
- Secure password encryption.

### 📊 Administrator Dashboard

- Manage customers and sellers.
- Manage and approve products.
- View environmental impact analytics.
- Monitor platform activities.

### 🔔 Notification System

- Order notifications.
- Promotional notifications.
- Sustainability tips.

## 🛠️ Technologies Used

| Technology      | Purpose                                    |
| --------------- | ------------------------------------------ |
| React.js        | Frontend development                       |
| JavaScript      | Application functionality                  |
| Java            | Backend development                        |
| Spring Boot     | Backend framework and REST API development |
| MySQL           | Relational database management             |
| Spring Security | Application security                       |
| JWT             | Token-based authentication                 |
| AWS S3          | Product image storage                      |
| REST APIs       | Frontend and backend communication         |
| Git & GitHub    | Version control and project management     |

## 🏗️ System Architecture

GreenCart follows a three-tier client-server architecture.

```text
             USERS
               |
               v
        REACT FRONTEND
               |
               | HTTP / REST API
               v
       SPRING BOOT BACKEND
               |
       -------------------
       |        |        |
       v        v        v
   CONTROLLER SERVICE REPOSITORY
                        |
                        v
                  MYSQL DATABASE

          AWS S3
     Product Image Storage
```

The React frontend communicates with the Spring Boot backend through REST APIs. The backend manages business logic, authentication, product management, order processing, and carbon scoring operations.

MySQL stores application data, while AWS S3 supports product image storage.

## 📂 Project Structure

```text
GreenCart/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── package-lock.json
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── [application-package]/
│   │       │           ├── controller/
│   │       │           ├── service/
│   │       │           ├── repository/
│   │       │           ├── model/
│   │       │           ├── dto/
│   │       │           ├── security/
│   │       │           └── config/
│   │       │
│   │       └── resources/
│   │
│   └── pom.xml
│
├── database/
│   └── schema.sql
│
├── greencart.png
├── README.md
└── .gitignore
```

*Note: This is an illustrative structure based on the documented architecture. Keep only folders and files that actually exist in your implementation. Include `pom.xml` if your backend uses Maven and `schema.sql` if you have a database export script.*

## 🗄️ Database

GreenCart uses **MySQL** as its relational database management system.

The database manages information related to:

- Users and user roles
- Customer profiles
- Seller profiles
- Products and categories
- Shopping carts and wishlists
- Orders and transactions
- Carbon footprint information
- Eco-scores and sustainability tracking
- Notifications

## 🌱 Carbon Scoring Model

The carbon scoring model is one of the core features of GreenCart.

The system uses carbon-related product information to calculate product-level carbon footprints and generate eco-score classifications.

The resulting sustainability information is displayed throughout the shopping experience, including product listings, product details, comparison views, and checkout summaries.

## 🎯 Project Objectives

- Integrate carbon footprint information into e-commerce.
- Encourage environmentally responsible purchasing decisions.
- Provide transparent product-level sustainability information.
- Support customers, sellers, and administrators through role-based dashboards.
- Evaluate the usability and effectiveness of carbon-awareness features.

## 🚀 Future Enhancements

- Integration with verified carbon footprint databases.
- More advanced sustainability analytics.
- Real-time logistics emission tracking.
- Improved sustainability recommendations.
- Enhanced environmental reporting.

## 👩‍💻 Author

**Kavithma Herath**

GreenCart – Carbon-Aware E-Commerce Platform

---

<p align="center">   <strong>GreenCart – Shop Smarter. Live Greener. Make Every Purchase Count. 🌍</strong> </p>
