# 📘 Flask Blog Web Application – Documentation

## 📌 Project Overview

This project is a **Flask-based Personal Blog Web Application** that allows users to register, log in, create blog posts, edit/delete them, and add comments. It demonstrates full-stack web development using Python and Flask.

---

## 🎯 Objectives

* Build a web application using Flask framework
* Implement user authentication (Login/Register/Logout)
* Perform CRUD operations on blog posts
* Integrate a comment system
* Use SQLite database for data storage
* Create responsive UI using Bootstrap

---

## ⚙️ Technologies Used

* Python
* Flask
* Flask-SQLAlchemy
* Flask-Login
* Flask-WTF
* SQLite
* HTML, CSS (Bootstrap)

---

## 📁 Project Structure

```
week8/
│
├── app/
│   ├── __init__.py
│   ├── models.py
│   ├── routes.py
│   └── forms.py
│
├── templates/
├── static/
├── config.py
├── run.py
└── requirements.txt
```

---

## 🔐 Features Implemented

* ✔ User Registration and Login
* ✔ Secure Password Hashing
* ✔ Logout Functionality
* ✔ Create, View, Edit, Delete Blog Posts
* ✔ Comment System on Posts
* ✔ Responsive UI using Bootstrap
* ✔ Flash Messages for User Feedback

---

## 🧠 Working Principle

1. User registers and logs into the system
2. Authenticated users can create blog posts
3. Posts are stored in SQLite database
4. Users can edit or delete their own posts
5. Users can view posts and add comments
6. Flask handles routing, templates, and database operations

---

## 🗄️ Database Design

### User Table:

* id
* username
* password_hash

### Post Table:

* id
* title
* content
* user_id

### Comment Table:

* id
* content
* user_id
* post_id

---

## ▶️ How to Run

1. Install dependencies:

```
pip install -r requirements.txt
```

2. Run the application:

```
python run.py
```

3. Open browser:

```
http://127.0.0.1:5000
```


## ✅ Conclusion

The project successfully demonstrates the implementation of a dynamic web application using Flask. It covers authentication, database interaction, and responsive UI design, fulfilling all the required objectives.

---
