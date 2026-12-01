<div align="center">

# 🛍️ ECartline — Full-Stack E-Commerce Platform

**A modern, responsive, and feature-rich full-stack e-commerce web application inspired by the usability of Amazon & Flipkart, built with React.js, Java, Spring Boot, and MySQL.**

[![React](https://img.shields.io/badge/React.js-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%20%2F%20MariaDB-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Maven](https://img.shields.io/badge/Maven-Build%20Tool-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

[Live Demo](#-quick-start-guide) • [Explore Features](#-key-features) • [Installation Guide](#-quick-start-guide) • [API Documentation](#-rest-api-documentation) • [Admin Portal](#-admin-dashboard)

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Product Catalog Showcase](#-product-catalog-showcase)
- [Quick Start Guide](#-quick-start-guide)
- [Environment Configuration](#-environment-configuration)
- [Database Setup & Schema](#-database-setup--schema)
- [REST API Documentation](#-rest-api-documentation)
- [Admin Dashboard](#-admin-dashboard)
- [Project Directory Structure](#-project-directory-structure)
- [Troubleshooting & FAQ](#-troubleshooting--faq)
- [Contributing & License](#-license)

---

## 🌟 Overview

**ECartline** is an end-to-end e-commerce solution designed to deliver a seamless shopping experience. It combines a clean, modern React.js user interface with a Java Spring Boot backend and a relational MySQL database.

The application includes a product catalogue across multiple shopping categories, including smartphones, laptops, electronics, home essentials, sports gear, fashion, footwear, beauty products, toys, furniture, travel products, bags, and accessories.

---

## 🚀 Key Features

### 🛒 Customer Storefront

* **Dynamic Home Page**:
  * Hero carousel with automated slide transitions.
  * Curated merchandising sections: *Today's Top Deals*, *Flagship Mobiles & Gadgets*, *Best Sellers*, and *Highest Rated by Customers*.
  * "Shop by Category" circular grid with responsive touch interactions.
* **Smart Search & Live Autocomplete**:
  * Case-insensitive search across product titles, categories, and descriptions.
  * Live suggestions with product thumbnail, category, rating, and price (where implemented).
* **Flipkart/Amazon-Style Filter System**:
  * Category selector with product counts.
  * Price range presets and custom minimum/maximum price filters.
  * Customer rating filters.
  * Discount filtering.
  * In-stock availability filter.
  * Removable active filter chips.
  * Sorting by featured products, price, rating, newest, and discount.
* **Interactive Product Details Page**:
  * Product images and thumbnail gallery.
  * Product offers and promotions (where configured).
  * Delivery pincode checker (where implemented).
  * Product quantity selection with stock validation.
  * Customer reviews and ratings.
* **Persistent Cart & Wishlist**:
  * Shopping cart management for customers.
  * Wishlist for saving products.
  * Cart quantity updates and item removal.
  * Guest cart support, if enabled in the frontend.
  * Stock validation before checkout.
* **Multi-Step Checkout & Orders**:
  * Delivery address collection and validation.
  * Available payment options as configured by the application.
  * Order placement and inventory updates.
  * Order status tracking.
  * Order cancellation and inventory restoration (where implemented).

### ⚡ Admin & Operations Portal

* Dashboard overview and store statistics (where implemented).
* Product catalogue management (Add, Edit, Delete).
* Inventory and stock management.
* Order fulfillment management and order-status updates.
* Administrative access to protected operations.

---

## 🏗️ System Architecture

```mermaid
graph TD
    Client["Client Browser (React.js, JSX, CSS)"]
    Server["Spring Boot REST API (Java)"]
    Controller["Controller Layer"]
    Service["Service Layer"]
    Repository["Spring Data JPA Repository"]
    DB[("MySQL Database")]

    Client -->|HTTP / JSON Requests| Server
    Server --> Controller
    Controller --> Service
    Service --> Repository
    Repository --> DB
    DB --> Repository
    Repository --> Service
    Service --> Controller
    Controller -->|JSON REST Responses| Client
