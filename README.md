# 🏢 Employee Management System (EMS)

A modern, responsive Employee Management System built with React, Vite, and Tailwind CSS. This application provides a comprehensive solution for task management with role-based access control for administrators and employees.

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [API & Data Flow](#-api--data-flow)
- [Authentication](#-authentication)
- [Components Overview](#-components-overview)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features

### 🔐 Authentication & Authorization
- **Role-based access control** (Admin/Employee)
- **Session persistence** using localStorage
- **Secure login system** with email/password validation

### 👨‍💼 Admin Features
- **Create and assign tasks** to employees
- **View all tasks** across the organization
- **Monitor task progress** and statistics
- **Manage employee assignments**

### 👨‍💻 Employee Features
- **View assigned tasks** with detailed information
- **Accept or reject** new task assignments
- **Mark tasks as complete** or failed
- **Track personal task statistics**
- **Real-time task status updates**

### 🎨 User Interface
- **Modern, responsive design** with Tailwind CSS
- **Dark theme** for better user experience
- **Intuitive navigation** and user-friendly interface
- **Real-time updates** without page refresh

## 🛠 Tech Stack

- **Frontend Framework:** React 18.2.0
- **Build Tool:** Vite 5.2.0
- **Styling:** Tailwind CSS 3.4.13
- **State Management:** React Context API
- **Data Storage:** Browser localStorage
- **Development Server:** Vite Dev Server
- **Package Manager:** npm

## 📋 Prerequisites

Before running this application, ensure you have the following installed:

- **Node.js** (version 16 or higher)
- **npm** (comes with Node.js)
- **Modern web browser** (Chrome, Firefox, Safari, Edge)

## 🚀 Installation

### Step 1: Clone the Repository
```bash
git clone <repository-url>
cd ems-main
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Start Development Server
```bash
npm run dev
```

### Step 4: Access the Application
Open your browser and navigate to:
```
http://localhost:5173
```

## 📖 Usage

### 🔐 Login Credentials

#### Admin Access
- **Email:** `admin@example.com`
- **Password:** `123`

#### Employee Access
Use any of the following employee credentials:

| Employee | Email | Password |
|----------|-------|----------|
| Arjun | `e@e.com` | `123` |
| Sneha | `employee2@example.com` | `123` |
| Ravi | `employee3@example.com` | `123` |
| Priya | `employee4@example.com` | `123` |
| Karan | `employee5@example.com` | `123` |

### 👨‍💼 Admin Workflow

1. **Login as Admin**
   - Use admin credentials to access the admin dashboard

2. **Create Tasks**
   - Fill in task details (title, description, date, category)
   - Assign tasks to specific employees by name
   - Submit to create new tasks

3. **Monitor Tasks**
   - View all tasks across the organization
   - Track task status and progress
   - Monitor employee performance

### 👨‍💻 Employee Workflow

1. **Login as Employee**
   - Use employee credentials to access employee dashboard

2. **View Tasks**
   - See all assigned tasks with detailed information
   - View task statistics and progress

3. **Manage Tasks**
   - Accept or reject new task assignments
   - Mark tasks as complete or failed
   - Update task status in real-time

## 📁 Project Structure

```
ems-main/
├── public/                 # Static assets
│   └── vite.svg
├── src/
│   ├── components/         # React components
│   │   ├── Auth/          # Authentication components
│   │   │   └── Login.jsx
│   │   ├── Dashboard/     # Dashboard components
│   │   │   ├── AdminDashboard.jsx
│   │   │   └── EmployeeDashboard.jsx
│   │   ├── TaskList/      # Task management components
│   │   │   ├── AcceptTask.jsx
│   │   │   ├── CompleteTask.jsx
│   │   │   ├── FailedTask.jsx
│   │   │   ├── NewTask.jsx
│   │   │   └── TaskList.jsx
│   │   └── other/         # Utility components
│   │       ├── AllTask.jsx
│   │       ├── CreateTask.jsx
│   │       ├── Header.jsx
│   │       └── TaskListNumbers.jsx
│   ├── context/           # React Context
│   │   └── AuthProvider.jsx
│   ├── utils/             # Utility functions
│   │   └── localStorage.jsx
│   ├── App.jsx           # Main application component
│   ├── main.jsx          # Application entry point
│   └── index.css         # Global styles
├── package.json          # Dependencies and scripts
├── vite.config.js        # Vite configuration
├── tailwind.config.js    # Tailwind CSS configuration
└── README.md            # This file
```

## 🔄 API & Data Flow

### Data Storage
- **localStorage:** Used for persistent data storage
- **Employee Data:** Stored as JSON in browser localStorage
- **Session Data:** User login state maintained in localStorage

### Data Structure

#### Employee Object
```javascript
{
  "id": 1,
  "firstName": "Arjun",
  "email": "e@e.com",
  "password": "123",
  "taskCounts": {
    "active": 2,
    "newTask": 1,
    "completed": 1,
    "failed": 0
  },
  "tasks": [
    {
      "active": true,
      "newTask": true,
      "completed": false,
      "failed": false,
      "taskTitle": "Update website",
      "taskDescription": "Revamp the homepage design",
      "taskDate": "2024-10-12",
      "category": "Design"
    }
  ]
}
```

#### Task Object
```javascript
{
  "active": boolean,
  "newTask": boolean,
  "completed": boolean,
  "failed": boolean,
  "taskTitle": string,
  "taskDescription": string,
  "taskDate": string,
  "category": string
}
```

## 🔐 Authentication

### Authentication Flow
1. **Login Form:** User enters email and password
2. **Validation:** System checks credentials against stored data
3. **Role Assignment:** User is assigned admin or employee role
4. **Session Storage:** Login state saved to localStorage
5. **Dashboard Redirect:** User redirected to appropriate dashboard

### Session Management
- **Automatic Login:** Users remain logged in across browser sessions
- **Logout:** Clear session data and redirect to login
- **Role-based Access:** Different interfaces for admin and employee

## 🧩 Components Overview

### Authentication Components
- **Login.jsx:** Login form with email/password validation

### Dashboard Components
- **AdminDashboard.jsx:** Admin interface with task creation and management
- **EmployeeDashboard.jsx:** Employee interface with task viewing and updates

### Task Management Components
- **CreateTask.jsx:** Form for creating and assigning new tasks
- **AllTask.jsx:** Display all tasks in the system
- **TaskList.jsx:** Main task list component with filtering
- **AcceptTask.jsx:** Component for accepting new tasks
- **CompleteTask.jsx:** Component for completed tasks
- **FailedTask.jsx:** Component for failed tasks
- **NewTask.jsx:** Component for new task notifications

### Utility Components
- **Header.jsx:** Navigation header with logout functionality
- **TaskListNumbers.jsx:** Task statistics display

## 🐛 Troubleshooting

### Common Issues

#### 1. Port Already in Use
```bash
# Error: Port 5173 is already in use
# Solution: Kill the process or use a different port
npm run dev -- --port 3000
```

#### 2. Dependencies Not Installed
```bash
# Error: Module not found
# Solution: Reinstall dependencies
npm install
```

#### 3. Build Errors
```bash
# Error: Build fails
# Solution: Clear cache and rebuild
npm run build
```

#### 4. Login Issues
- **Admin Login:** Ensure you're using `admin@example.com` (not `admin@me.com`)
- **Employee Login:** Use exact email addresses from the employee list
- **Password:** All passwords are `123`

### Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linting
npm run lint

# Update browserslist database
npx update-browserslist-db@latest
```

## 🤝 Contributing

### How to Contribute
1. **Fork the repository**
2. **Create a feature branch:** `git checkout -b feature-name`
3. **Make your changes**
4. **Test thoroughly**
5. **Commit your changes:** `git commit -m 'Add feature'`
6. **Push to branch:** `git push origin feature-name`
7. **Submit a pull request**

### Code Style Guidelines
- Use **functional components** with hooks
- Follow **React best practices**
- Use **Tailwind CSS** for styling
- Maintain **consistent naming conventions**
- Add **comments** for complex logic

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support and questions:
- **Email:** [your-email@example.com]
- **Issues:** Create an issue in the repository
- **Documentation:** Refer to this README

---

**Built with ❤️ using React, Vite, and Tailwind CSS**
