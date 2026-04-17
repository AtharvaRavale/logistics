# TNS Enterprises - Road Safety Equipment Website

A professional **Django web application** for showcasing and managing road safety and industrial safety products.  
This project is designed for a safety equipment business and includes product display, authentication, profile management, media uploads, and a responsive front-end.

## Live Demo
[View Live Project](https://atharvarr.pythonanywhere.com/)

## GitHub Repository
[View Source Code](https://github.com/AtharvaRavale/logistics)

---

## About the Project

TNS Enterprises is a web-based platform built with Django for displaying and managing safety-related products such as helmets, jackets, shoes, and goggles.  
The website provides a clean interface for users to browse products, learn about the company, contact the business, and manage accounts.

It also includes protected product management features for authenticated users and supports image uploads using Django media handling.

---

## Features

- Responsive Django website for a safety equipment business
- Homepage with hero carousel and featured categories
- Product listing page
- Product edit and delete functionality
- User registration and login system
- User profile page
- Logout functionality
- Admin login support
- Media upload support for product images
- About Us and Contact pages
- Bootstrap-based responsive design
- Animated UI elements and modern layout

---

## Product Categories Highlighted

- Safety Helmets
- Safety Jackets
- Safety Shoes
- Safety Goggles

---

## Screenshots

### Home Page
![Home Page](Mainproject/screenshots/home.png)

### Products Page
![Products Page](Mainproject/screenshots/products.png)



---

## Tech Stack

- **Backend:** Django 4
- **Frontend:** HTML, CSS, Bootstrap 5
- **Database:** SQLite3
- **Authentication:** Django Authentication System
- **Media Handling:** Django Media Files
- **Hosting:** PythonAnywhere
- **Language:** Python

---

## Apps Used

This project is organized into multiple Django apps:

- `home`
- `products`
- `contact`
- `about_us`
- `accounts`

---

## Project Structure

```bash
logistics/
├── Mainproject/
│   ├── safetyMaterial/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── asgi.py
│   │   ├── wsgi.py
│   │   └── ...
│   ├── home/
│   ├── products/
│   ├── contact/
│   ├── about_us/
│   ├── accounts/
│   ├── static/
│   ├── media/
│   ├── templates/
│   ├── db.sqlite3
│   ├── manage.py
│   └── requirements.txt
├── screenshots/
└── README.md




Main Functionalities
User Authentication
Register with first name, last name, email, phone, and password
Login using email and password
Logout securely
View profile after login
Product Management
View all products
Edit product details
Delete products
Upload product images
Business Website Pages
Home page
Products page
About Us page
Contact page
Admin login access
Installation and Setup
1. Clone the repository
git clone https://github.com/AtharvaRavale/logistics.git
cd logistics/Mainproject
2. Create a virtual environment
python -m venv venv
3. Activate the virtual environment

Windows

venv\Scripts\activate

Mac/Linux

source venv/bin/activate
4. Install dependencies
pip install -r requirements.txt

If requirements.txt is not fully updated, install Django manually:

pip install django
5. Run migrations
python manage.py migrate
6. Create superuser
python manage.py createsuperuser
7. Start the development server
python manage.py runserver
8. Open in browser
http://127.0.0.1:8000/
Routes Overview
/ → Home page
/accounts/login/ → User login
/accounts/register/ → User registration
/accounts/profile/ → User profile
/accounts/logout/ → Logout
/products/products/ → Product listing
/products/edit-product/<id>/ → Edit product
/products/delete-product/<id>/ → Delete product
/about-us/ → About page
/contact/ → Contact page
/admin/ → Django admin panel