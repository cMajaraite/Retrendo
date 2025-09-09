# 🛍️ Retrendo

**Retrendo** is a secondhand e-commerce web application inspired by Vinted, built as a group project at *EC Utbildning*.  
The site allows users to browse used products, add items to categories, mark favorites, and manage their shopping cart.  
It was developed to practice building a full-stack application with **JavaScript, Express, EJS templates, and SQLite**.  
I developed it together with my classmates [Isabelle](https://github.com/IsabelleBan), [Olena](https://github.com/OS136), [Veronica](https://github.com/Veronica3999).

---

## ✨ Features

### User features
- Browse and search products  
- Filter and sort products by price, size, brand, condition, and color  
- Add/remove items from the shopping cart  
- Mark favorites (saved with localStorage)  
- Browse products by categories (Dam, Herr, Elektronik)  

### Admin features
- Add, edit, and delete products  
- Upload product images with Multer & Sharp  
- Manage categories and product attributes  
- Automatic slug generation for products  
- Display created/updated dates  

---

## 🛠 Tech Stack

**Frontend**  
- HTML5 / CSS3  
- Vanilla JavaScript (ES6+)  
- EJS (server-side templates)  

**Backend**  
- Node.js  
- Express.js  
- SQLite / Better-SQLite3  
- Multer (file uploads)  
- Sharp (image processing)  
- Express-session, cookie-parser  

**Other Tools**  
- Nodemon (dev server reload)  
- Morgan (logging)  

---

## Installation

### 1. Clone the repository:
git clone https://github.com/cMajaraite/Retrendo.git

### 2. Navigate into the project

```
cd retrendo
code .
```

### 3. Install dependencies: 

```
npm ci
(clean install från package-lock.json)
```

### 4. Start the application:

```
npm start
```

### 5. Open your browser: 
Go to: http://localhost:3000
