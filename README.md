# Frontend Authentication Dashboard Web App

## 📝 Overview

This project was built as part of the **Frontend Developer Intern Assignment**. It demonstrates a **full-stack web application** with secure user authentication, protected dashboard routes, and CRUD operations on a sample entity.

The main goal is to showcase:

* Modern, scalable frontend architecture
* Integration with a lightweight backend
* Secure JWT-based authentication
* Responsive and clean UI/UX

---

## 🚀 Tech Stack

| Layer          | Technology        |
| -------------- | ----------------- |
| Frontend       | React.js          |
| Styling        | TailwindCSS       |
| Backend        | Node.js + Express |
| Database       | MongoDB           |
| Authentication | JWT + bcrypt      |

---

## ✨ Features

### Authentication

* User Signup & Login with JWT-based session
* Logout functionality
* Protected dashboard routes

### Dashboard

* Display user profile fetched from backend
* CRUD operations on a sample entity (Tasks / Notes / Posts)
* Search and filter functionality
* Responsive UI design

### Security

* Password hashing using bcrypt
* JWT token verification for protected routes
* Client and server-side input validation

---

## 📂 Project Structure

```
project/
│
├── client/         # Frontend (React)
│   ├── src/
│   └── package.json
│
├── server/         # Backend (Node.js + Express)
│   ├── src/
│   └── package.json
│
├── docs/           # API documentation / Postman collection
│
└── README.md
```

---

## ⚙️ Setup & Run Locally

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### 2️⃣ Setup Frontend

```bash
cd client
npm install
npm start
```

### 3️⃣ Setup Backend

```bash
cd server
npm install
npm run dev
```

### 4️⃣ Environment Variables

Create a `.env` file inside `server/` folder:

```
PORT=5000
JWT_SECRET=your-secret-key
MONGO_URI=your-mongodb-connection-string
```

---

## 🧪 API Endpoints / Postman

* **POST /api/auth/signup** → Register a new user
* **POST /api/auth/login** → Login user & get JWT
* **GET /api/user/profile** → Fetch user profile
* **PUT /api/user/profile** → Update profile
* **CRUD /api/items** → Create, Read, Update, Delete sample entity

*(Postman collection included in `/docs` folder)*

---

## 📦 Scalability & Production Notes

* Modular folder structure for easy scaling
* Separation of frontend & backend code
* Ready for deployment on **Vercel / Netlify (frontend)** & **Render / Railway (backend)**
* Can integrate role-based access control, caching, and microservices in the future

---

## 🎨 UI/UX Highlights

* Fully responsive design
* Clean, intuitive dashboard interface
* Forms with proper validation
* Smooth user interactions

---

## 🤝 Contribution

Pull requests are welcome! For major changes, please open an issue first.

---

