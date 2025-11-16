# 📝 To-Do App

A full-stack To-Do application built with **Next.js** frontend and **Express.js** backend.

## 🚀 Features

- ✅ User Authentication (Signup/Login/Logout)
- ✅ Create, Read, Update, Delete To-Dos
- ✅ RESTful API Backend
- ✅ Modern React UI with Next.js
- ✅ CORS enabled for cross-origin requests
- ✅ Error handling and validation

## 📁 Project Structure

```
to-do-app/
├── my-app/              # Next.js Frontend
│   ├── components/      # React components
│   ├── pages/          # Next.js pages
│   ├── styles/         # CSS styles
│   ├── config/         # Configuration files
│   └── package.json    # Frontend dependencies
│
└── my-app-backend/     # Express.js Backend
    ├── routes/         # API routes
    │   ├── auth.js     # Authentication endpoints
    │   └── todos.js    # Todo CRUD endpoints
    ├── middleware/     # Custom middleware
    ├── data/           # Data storage
    ├── server.js       # Server entry point
    └── package.json    # Backend dependencies
```

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js
- **Language:** JavaScript
- **Styling:** CSS

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Middleware:** CORS, Body-parser

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/to-do-app.git
cd to-do-app
```

### 2. Setup Backend

```bash
cd my-app-backend
npm install
npm start
```

Backend will run on **http://localhost:5000**

### 3. Setup Frontend

Open a new terminal:

```bash
cd my-app
npm install
npm run dev
```

Frontend will run on **http://localhost:3000**

## 📡 API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user

### To-Dos
- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create new todo
- `PUT /api/todos/:id` - Update todo
- `DELETE /api/todos/:id` - Delete todo

## 🧪 Testing

Visit **http://localhost:5000** to see API documentation.

## 📦 Installation

### Backend Dependencies
```bash
cd my-app-backend
npm install express cors body-parser
```

### Frontend Dependencies
```bash
cd my-app
npm install
```

## 🎯 Usage

1. Start the backend server first
2. Then start the frontend development server
3. Open **http://localhost:3000** in your browser
4. Create an account or login
5. Start managing your to-dos!

## 🔧 Configuration

### Backend Port
Default: `5000`  
Change in `my-app-backend/server.js`:
```javascript
const PORT = process.env.PORT || 5000;
```

### Frontend Port
Default: `3000`  
Configured in Next.js automatically.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**Siddhant Bajpai**
- GitHub: [@siddhantbajpai](https://github.com/siddhantbajpai)
- Email: bajpaisiddhant94@gmail.com

## 🙏 Acknowledgments

- Next.js team for the amazing framework
- Express.js for the robust backend framework

---

**Made with ❤️ by Siddhant Bajpai**
