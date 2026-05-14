# 🎓 Student Management REST API

A fully interactive REST API simulator for Student Management System built with HTML, CSS, and JavaScript.

## 📌 Project Overview

This project demonstrates a complete **RESTful API** design for a university student management system with live interactive testing.

## 🚀 Features

- ✅ Full CRUD Operations (Create, Read, Update, Delete)
- ✅ Student Management
- ✅ Course Management
- ✅ Grade Management
- ✅ JWT Authentication simulation
- ✅ Live API Tester (no backend needed)
- ✅ Beautiful dark-themed UI

## 📡 API Endpoints

### Students
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/students` | Get all students |
| POST | `/api/students` | Create new student |
| GET | `/api/students/{id}` | Get student by ID |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |

### Courses
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/courses` | Get all courses |
| POST | `/api/courses` | Create new course |
| POST | `/api/students/{id}/enroll` | Enroll student in course |

### Grades
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/students/{id}/grades` | Get student grades |
| POST | `/api/grades` | Add grade |

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Login and get JWT token |

## 🛠️ Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Google Fonts (JetBrains Mono, Syne)

## 📂 Project Structure

```
student-api-project/
│
├── index.html      → Main API file
└── README.md       → Project documentation
```

## ▶️ How to Run

1. Clone the repository
2. Open `index.html` in any browser
3. Select an endpoint from the sidebar
4. Click **SEND** to test

## 👨‍💻 Author

**Khuda Bux**  
QUEST — Quaid-e-Awam University of Engineering, Science & Technology  
Nawabshah, Pakistan

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
