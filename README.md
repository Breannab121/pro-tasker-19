# Pro-Tasker – Full Stack Task Manager App (MERN)

Pro-Tasker is a full-featured task management application built using the MERN stack (MongoDB, Express.js, React.js, Node.js). This project is designed to simplify task tracking and collaboration within teams by offering intuitive dashboards, automation, and user roles.

## 🚀 Features

- **User Dashboard**  
  View assigned tasks, track individual progress, and get insights on upcoming deadlines.

- **Task Management**  
  Create, update, and manage tasks with titles, descriptions, due dates, and priority levels.

- **Automated Status Updates**  
  Task statuses update automatically based on checklist completion—no manual tracking required.

- **Team Collaboration**  
  Assign tasks to multiple users and monitor completion progress across the team.

- **Role-Based Login System**  
  Login as an **Admin** to manage users and tasks globally, or as a **User** to manage your own assignments.

## 🛠️ Tech Stack

- **Frontend**: React.js  
- **Backend**: Node.js, Express.js  
- **Database**: MongoDB  
- **Authentication**: JWT-based Auth system  
- **Styling**: Tailwind CSS / CSS Modules (based on your choice)

## 📂 Folder Structure
/backend
├── controllers/
├── models/
├── routes/
├── config/
└── server.js
/frontend
├── components/
├── pages/
├── context/
├── utils/
└── App.js

## 🧪 Functionality Overview

- User registration & login  
- Role-based routing and access  
- Task creation with priorities and due dates  
- Task assignment to one or more users  
- Task status automation through checklist tracking  
- Dashboard view for both Admins and Users  
- Task filtering and real-time updates

## 🔐 Authentication

- Users authenticate via JWT tokens.  
- Role context is stored to determine view access (Admin vs. User).  
- Protected routes ensure secure access to sensitive data.
