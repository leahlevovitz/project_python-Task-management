# Task Management System

A Django-based task management application with user authentication, team management, and task tracking capabilities.

## Overview

This is a web application built with Django that allows teams to create, manage, and track tasks efficiently. Users can register, set up their profiles, and organize tasks within their teams.

## Features

- **User Authentication**
  - User registration with username and password
  - Secure login/logout functionality
  - Profile management after registration

- **Team Management**
  - Create and manage teams
  - Assign users to teams
  - Support for multiple roles (Manager, Employee)

- **Task Management**
  - Create new tasks with title and description
  - Set due dates for tasks
  - Track task status (New, In Progress, Completed)
  - Assign tasks to team members
  - Edit and update task details
  - View all team tasks in a list

- **Role-Based System**
  - Manager role for team leaders
  - Employee role for team members
  - Access control based on roles

## Tech Stack

- **Backend**: Django 6.0.1
- **Database**: SQLite
- **Frontend**: HTML, CSS, Django Templates
- **Authentication**: Django's built-in authentication system

## Project Structure

```
project_python-Task-management/
├── manage.py                 # Django management script
├── db.sqlite3               # SQLite database
├── myproject/               # Project configuration
│   ├── settings.py          # Django settings
│   ├── urls.py              # URL routing
│   ├── wsgi.py              # WSGI configuration
│   └── asgi.py              # ASGI configuration
├── tasks/                   # Main application
│   ├── models.py            # Database models (Task, Team, Profile)
│   ├── views.py             # View logic
│   ├── urls.py              # App URL patterns
│   ├── forms.py             # Form definitions
│   ├── admin.py             # Admin configuration
│   ├── signals.py           # Django signals
│   ├── migrations/          # Database migrations
│   ├── static/
│   │   └── style.css        # Application styles
│   └── templates/
│       ├── base.html        # Base template
│       ├── registration/    # Authentication templates
│       │   ├── login.html
│       │   ├── register.html
│       │   └── setup_profile.html
│       └── tasks/          # Task templates
│           ├── task_list.html
│           ├── create_task.html
│           └── edit_task.html
```

## Installation

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd project_python-Task-management
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply database migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create a superuser (optional)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the development server**
   ```bash
   python manage.py runserver
   ```

7. **Access the application**
   - Open your browser and go to `http://localhost:8000`

## Database Models

### User
- Django's built-in User model with username and password

### Profile
- Links a User to a Team
- Stores the user's role (Manager or Employee)

### Team
- Represents a team/group
- Contains multiple users and tasks

### Task
- Title and description
- Due date
- Status (New, In Progress, Completed)
- Assigned to a team and optionally to a specific user

## Usage

1. **Register a New Account**
   - Go to the registration page and create a new account
   - Set up your profile by selecting a team and role

2. **Create a Task**
   - Navigate to the task creation page
   - Fill in task details (title, description, due date)
   - Select the team and optional assignee

3. **View Tasks**
   - View all tasks in your team on the task list page
   - Filter by status or assigned user

4. **Edit Tasks**
   - Click on a task to edit its details
   - Update status, assignee, or due date

## Admin Panel

- Access the Django admin panel at `http://localhost:8000/admin`
- Manage users, teams, tasks, and profiles
- Create/delete teams and manage user roles

## Future Enhancements

- Add task priority levels
- Implement task comments and activity tracking
- Add email notifications for task assignments
- Create task filtering and search functionality
- Add task categories/tags
- Implement user permissions system
- Add REST API endpoints


## 💡 What I learned
- Modeling the relations between users, profiles, teams and tasks in Django models first made the views and permissions much simpler to write.
- Django's built-in auth and admin panel cover a lot of what I would otherwise build by hand.
