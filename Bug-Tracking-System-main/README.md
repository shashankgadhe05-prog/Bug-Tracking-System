HEAD
# Bug-Tracking-System
# BugTracker - Complete Bug Tracking System

A comprehensive bug tracking application built with Flask, MongoDB, and modern web technologies. Features role-based access control, real-time dashboards, and comprehensive bug management.

## 🚀 Features

### 🔐 Authentication & Authorization
- **Secure Login System** with bcrypt password hashing
- **Role-Based Access Control** (Admin, Developer, Tester)
- **Session Management** with automatic logout
- **Protected Routes** with decorators

### 📊 Dashboards
- **Admin Dashboard**: System overview, user management, analytics
- **Developer Dashboard**: Assigned bugs, progress tracking
- **Tester Dashboard**: Bug reporting, test case management

### 🐛 Bug Management
- **Comprehensive Bug Reporting** with validation
- **Bug Assignment** to developers
- **Status Tracking** (Open, In Progress, Resolved, Closed)
- **Priority & Severity** classification
- **Comments & Discussion** on bugs
- **File Attachments** support
- **Search & Filtering** capabilities

### 📈 Analytics & Reporting
- **Real-time Statistics** and charts
- **Performance Metrics** for developers and testers
- **Project-wise Bug Distribution**
- **Trend Analysis** and reporting
- **Export Functionality** (planned)

### 👥 User Management
- **User Registration** with role assignment
- **Profile Management**
- **Activity Tracking**
- **Permission Management**

## 🛠️ Technology Stack

- **Backend**: Flask (Python)
- **Database**: MongoDB with PyMongo
- **Frontend**: HTML5, CSS3, JavaScript
- **Charts**: Chart.js
- **Icons**: Font Awesome
- **Authentication**: bcrypt

## 📋 Installation & Setup

### Prerequisites
- Python 3.8+
- MongoDB
- pip package manager

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd bugtracker
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Start MongoDB**
   ```bash
   # Make sure MongoDB is running on localhost:27017
   mongod
   ```

4. **Initialize the database**
   ```bash
   python init_database.py
   ```

5. **Run the application**
   ```bash
   python app.py
   ```

6. **Access the application**
   - Open browser and go to `http://localhost:5000`
   - Use the demo credentials provided after database initialization

## 🔐 Demo Login Credentials

After running `init_database.py`, use these credentials:

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | admin123 |
| Developer | john_dev | dev123 |
| Developer | sarah_dev | dev123 |
| Tester | mike_tester | test123 |
| Tester | lisa_tester | test123 |

## 📱 Usage Guide

### For Testers
1. **Login** with tester credentials
2. **Report Bugs** using the "Report New Bug" button
3. **View All Bugs** in the system
4. **Add Comments** to bugs you reported
5. **Track Progress** of your reported bugs

### For Developers
1. **Login** with developer credentials
2. **View Assigned Bugs** on your dashboard
3. **Update Bug Status** as you work on them
4. **Add Comments** with progress updates
5. **Mark Bugs as Resolved** when completed

### For Admins
1. **Login** with admin credentials
2. **Manage Users** in User Management section
3. **View Analytics** and reports
4. **Assign Bugs** to developers
5. **Monitor System** performance and activity

## 🗄️ Database Schema

### Users Collection
```javascript
{
  "username": "string",
  "password": "hashed_string",
  "role": "admin|developer|tester",
  "email": "string",
  "full_name": "string",
  "created_at": "datetime",
  "is_active": "boolean"
}
```

### Bugs Collection
```javascript
{
  "title": "string",
  "description": "string",
  "status": "Open|In Progress|Resolved|Closed",
  "priority": "High|Medium|Low",
  "severity": "Critical|Major|Minor|Trivial",
  "project": "string",
  "created_by": "username",
  "assigned_to": "username",
  "created_at": "datetime",
  "updated_at": "datetime",
  "steps_to_reproduce": "string",
  "environment": "string",
  "tags": ["array", "of", "strings"]
}
```

### Comments Collection
```javascript
{
  "bug_id": "ObjectId",
  "user": "username",
  "comment": "string",
  "created_at": "datetime",
  "is_internal": "boolean"
}
```

## 🔧 Configuration

### Environment Variables
- `MONGO_URI`: MongoDB connection string
- `SECRET_KEY`: Flask secret key for sessions

### Customization
- Modify `app.py` for route customization
- Update templates in `templates/` folder
- Customize styles in `static/css/`
- Add new features by extending the models

## 📊 Features Implemented

### ✅ Completed Features
- [x] User authentication and authorization
- [x] Role-based access control
- [x] Bug reporting with validation
- [x] Bug assignment and tracking
- [x] Comments system
- [x] Dashboard analytics
- [x] User management
- [x] Real-time statistics
- [x] Responsive design
- [x] Demo data generation

### 🚧 Planned Features
- [ ] Email notifications
- [ ] File attachments
- [ ] Advanced search and filtering
- [ ] API endpoints
- [ ] Export functionality
- [ ] Mobile app
- [ ] Real-time notifications

## 🐛 Bug Reporting

To report bugs in this BugTracker system:
1. Login as a tester
2. Click "Report New Bug"
3. Fill in the required details
4. Submit the bug report

## 📞 Support

For support and questions:
- Check the documentation
- Review the code comments
- Contact the development team

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

**Happy Bug Tracking! 🐛✨**
>>>>>>> 26e02a3 (Initial commit - Bug Tracking System project)
