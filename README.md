📌 Project Description

This project is a Java Swing-based E-Commerce Desktop Application that simulates a complete online shopping experience using core Java and GUI components. The application allows users to browse products by category, view subcategories, add items to a cart, and complete purchases through a simple payment system.

Built entirely using Core Java and Swing, this project demonstrates how real-world shopping workflows can be implemented without external frameworks. It includes structured product navigation, cart management, payment simulation, and receipt generation — all within a multi-window desktop interface.

🛒 Application Overview

The application replicates a simplified version of an online shopping platform.
Users can navigate through multiple product categories such as:

Electronics

Fashion

Home Decor

Groceries

Furniture

Each category contains multiple subcategories and products, organized using hierarchical data structures.

The system uses multiple Swing windows (JFrame) to simulate different stages of an e-commerce platform, including product browsing, cart review, checkout, payment, and receipt generation.

✨ Key Features
🧭 Category-Based Navigation

Multi-level browsing (Category → Subcategory → Products)

Dynamic UI navigation using Swing frames

Scrollable lists and tables

📦 Product Management

Preloaded product catalog

Structured product details:

Name

Description/Brand

Price

🛍️ Cart System

Add-to-cart functionality

Persistent cart during session

Checkout view with selected products

⚡ Buy Now Option

Instant purchase of a single product

Separate flow from cart checkout

💳 Payment Simulation

Supports two payment methods:

1️⃣ UPI Payment

Accepts UPI ID input

Basic validation

2️⃣ Card Payment

Cardholder name

Card number validation

CVV validation

🧾 Receipt Generation

Auto-generated receipt window

Displays:

Item list

Subtotal

GST calculation (18%)

Final total amount

🧠 Concepts Demonstrated

This project showcases strong understanding of:

Java Swing GUI development

Multi-frame desktop applications

Event-driven programming

Table models (JTable, DefaultTableModel)

Object-oriented design

Hierarchical data modeling

Cart and transaction logic

Input validation

Modular class design

🏗️ Technical Implementation

The application is built using a modular class structure:

MainFrame → Category selection

SubCategoryFrame → Subcategory navigation

ProductFrame → Product listing and actions

CartFrame → Checkout interface

PaymentFrame → Payment handling

ReceiptFrame → Invoice generation

Data is stored using custom model classes:

Category

SubCategory

Product

Cart

The catalog is preloaded using structured arrays, enabling fast in-memory access and smooth UI rendering.

🎯 Learning Objective

The primary goal of this project is to build a real-world GUI application using pure Java, demonstrating how core programming concepts can be applied to simulate an industry-like system.

This project helps developers understand:

Desktop application architecture

UI navigation patterns

Real-time state management

Payment workflow simulation

Practical use of OOP in GUI systems

🚀 Future Enhancements

Database integration (MySQL / SQLite)

Login & user accounts

Product search and filters

Image support for products

Order history tracking

Admin panel

REST API backend integration

Modern UI styling (JavaFX / FlatLaf)
