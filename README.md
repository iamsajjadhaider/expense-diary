Expense Diary 📱💰

A mobile-optimized expense diary web application built with React.js frontend, Node.js backend, and MongoDB. Features beautiful mobile-first design, user authentication, and comprehensive expense tracking.


🚀 Features

Mobile-First Design: Beautiful, responsive interface optimized for mobile devices

User Authentication: Secure login/registration with JWT tokens

Expense Management: Add, view, and delete expenses with categories

Expense Categories: Food, Transport, Entertainment, Shopping, Bills, Healthcare, Education, Other

Real-time Tracking: Live total expense calculation

Docker Containerization: Easy deployment with Docker Compose

🛠️ Tech Stack
Frontend: React.js, CSS3, Axios

Backend: Node.js, Express.js, JWT, bcryptjs

Database: MongoDB with Mongoose ODM

Containerization: Docker, Docker Compose

Authentication: JWT (JSON Web Tokens)


📦 Installation & Setup

Prerequisites
Docker

Docker Compose

Quick Start
Clone the repository

bash
git clone <repository-url>
cd expense-diary
Start the application

bash
docker-compose up --build
Access the application

Frontend: http://localhost:3000

Backend API: http://localhost:5000

MongoDB: localhost:27017


🏗️ Project Structure

expense-diary/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── server.js
│   ├── models/
│   ├── routes/
│   └── middleware/
└── frontend/
    ├── Dockerfile
    ├── package.json
    ├── public/
    └── src/
        ├── components/
        ├── contexts/
        └── App.js

🔧 API Endpoints

Authentication
POST /api/auth/register - User registration

POST /api/auth/login - User login

Expenses
GET /api/expenses - Get all user expenses

POST /api/expenses - Create new expense

PUT /api/expenses/:id - Update expense

DELETE /api/expenses/:id - Delete expense


🎨 Features Overview

Authentication System
Secure user registration and login

JWT-based session management

Password hashing with bcrypt

Expense Management
Add expenses with amount, category, and description

View expense history with dates

Delete unwanted expenses

Categorized spending (8 categories)

Real-time total expense calculation

Mobile Optimization
Responsive design that works perfectly on mobile devices

Touch-friendly interface

Mobile-app-like experience

Optimized for small screens


🔒 Environment Variables

Backend (.env)
env
JWT_SECRET=your_jwt_secret_key
MONGODB_URI=mongodb://mongo:27017/expense-diary
NODE_ENV=production
Frontend (.env)
env
ESLINT_NO_DEV_ERRORS=true
DISABLE_ESLINT_PLUGIN=true
🐛 Troubleshooting
Common Issues
Permission Errors

bash
docker system prune -a
docker-compose build --no-cache
Port Already in Use

Stop other services on ports 3000, 5000, 27017

Or modify ports in docker-compose.yml

Container Issues

docker compose down
docker compose up --build


📱 Usage
Register: Create a new account

Login: Sign in with your credentials

Add Expenses: Use the form to add new expenses

Track Spending: View your expense history and totals

Manage: Delete expenses as needed

🤝 Contributing
Fork the repository

Create a feature branch

Commit your changes

Push to the branch

Create a Pull Request

📄 License
This project is licensed under the MIT License.

🙏 Acknowledgments
Built with React.js and Node.js

Mobile-first design principles

Docker for containerization

MongoDB for data persistence
