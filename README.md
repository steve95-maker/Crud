# B2 CRUD
# B2-CRUD Application

## Overview
B2-CRUD is a full-stack web application built with **Node.js, Express, and MongoDB**, allowing users to manage code snippets. The application follows **MVC architecture** and includes authentication, authorization, and full CRUD functionality for managing snippets.

## Features
- **User Authentication**: Users can register, log in, and log out.
- **Authorization**: Only authenticated users can create, edit, and delete their own snippets.
- **Snippet Management**: Users can create, view, update, and delete code snippets.
- **Guest Access**: Unauthenticated users can view snippets but cannot modify them.
- **Flash Messages**: Users receive clear notifications.
- **Session-Based Authentication**: Uses `express-session` for authentication.
- **Security Measures**: Protects against XSS and other vulnerabilities.
- **Error Handling**: Returns proper status codes (403, 404, 500).


## Installation
### **Prerequisites**
Ensure you have the following installed:
- **Node.js**
- **MongoDB**
- **Git**

### **Clone the Repository**
```sh
git clone git@gitlab.lnu.se:1dv528/student/mt223im/b2-crud.git
cd b2-crud
```

### **Install Dependencies**
```sh
npm install
```

### **Set Up Environment Variables**
Create a `.env` file in the project root and configure it as follows:
```
PORT: 3000
MONGO_URI=your-mongodb-connection-string
SESSION_SECRET=your-secret-key
```

### **Run the Application**
```sh
npm start
```
The application will run on `http://localhost:3000`

### **Run Linter**
Ensures the code follows the required style guidelines:
```sh
npm run lint
```
