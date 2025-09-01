# Jobify MERN 🚀

A full-stack **job tracking platform** built with the **MERN stack** (MongoDB, Express, React, Node.js).  
This app helps users **manage job applications**, track progress, and view **analytics** — all with secure authentication.

---

## ✨ Features

- 🔐 **Authentication & Authorization**  
  - JWT with HttpOnly cookies  
  - Password hashing with bcrypt  
  - Role-based route protection  

- 📑 **Job Management**  
  - Create, update, delete job entries  
  - Filter by status, type, and search  
  - Pagination for large datasets  

- 📊 **Analytics Dashboard**  
  - Monthly applications chart (MongoDB aggregation)  
  - Status breakdown (pending, interview, declined)  

- ⚡ **Production Ready**  
  - Security: Helmet, XSS-clean, Mongo sanitize  
  - Error handling middleware  
  - Centralized API routes  

- 🌐 **Deployment**  
  - MongoDB Atlas  
  - Hosted on [Render](https://render.com/)  
  - CI/CD with GitHub integration  

---

## 🛠️ Tech Stack

- **Frontend:** React, Context API, Axios  
- **Backend:** Node.js, Express.js, JWT, bcrypt  
- **Database:** MongoDB (Atlas)  
- **Security:** Helmet, xss-clean, express-mongo-sanitize  
- **Deployment:** Render (server + client build served by Express)  

---

## 📂 Project Structure

jobify-mern/
├── client/ # React frontend
├── controllers/ # Auth & Jobs controllers
├── db/ # MongoDB connection
├── middleware/ # Auth, error handling
├── models/ # Mongoose schemas
├── routes/ # API routes
├── utils/ # Cookie + permissions
├── server.js # Express entry point
├── package.json
└── README.md


---

## ⚙️ Setup (Local Development)

### 1) Clone repo
```bash
git https://github.com/priyanshurai007/Jobify.git
