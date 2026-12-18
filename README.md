# 🚀 HireMe – Job Matching Platform

A comprehensive full-stack job-matching platform that connects skilled workers with employers through location-based job discovery, real-time location tracking, and intelligent filtering.

HireMe helps workers discover nearby employment opportunities and enables employers to find, hire, and manage skilled workers efficiently.

---

## 📌 Project Overview

HireMe is a full-stack web application designed to simplify the hiring process by connecting workers and employers through a centralized platform.

### 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Routing | React Router |
| API Requests | Axios |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Authentication | JWT, bcryptjs |
| Validation | Joi, React Form Validation |
| Notifications | React Toastify |
| Location Services | Browser Geolocation API |

---

## ✨ Key Features

### 👷 Worker Features

- Create and manage detailed worker profiles.
- Add skills, experience, and availability.
- Real-time GPS location tracking and updates.
- Discover nearby jobs based on current location.
- Advanced job filtering by wages, working hours, distance, and skills.
- Apply for available job opportunities.
- Manage job applications.
- Accept or reject direct hiring requests.
- Manage availability status (Open / Working).
- View employer ratings and feedback.

### 🏢 Employer Features

- Create and manage business profiles.
- Update business location using GPS coordinates.
- Post job opportunities with detailed requirements.
- View and manage job listings.
- Review worker applications and profiles.
- Find nearby available workers.
- Send direct hiring requests to workers.
- Track worker assignments and status.
- Accept or reject applications.
- Complete or cancel worker assignments.
- Rate and provide feedback to workers.

---

## 📂 Project Structure

```text
HireMe/
│
├── backend/
│   ├── src/
│   │   ├── config/              # Database configuration
│   │   ├── controllers/         # Application business logic
│   │   ├── middleware/          # Authentication and authorization
│   │   ├── models/              # Database models
│   │   ├── routes/              # API routes
│   │   ├── services/             # Business services
│   │   ├── utils/               # Helper functions
│   │   └── validators/          # Joi validation schemas
│   │
│   ├── .env
│   ├── database_schema.sql
│   ├── update_fks.sql
│   └── index.js
│
└── frontend/
    ├── src/
    │   ├── components/
    │   │   ├── common/          # Reusable components
    │   │   ├── employer/        # Employer components
    │   │   └── worker/          # Worker components
    │   │
    │   ├── context/             # Authentication context
    │   ├── pages/               # Application pages
    │   ├── services/            # API services
    │   ├── hooks/               # Custom React hooks
    │   ├── utils/               # Utility functions
    │   ├── App.jsx
    │   ├── main.jsx
    │   └── index.css
    │
    ├── tailwind.config.js
    ├── vite.config.js
    └── package.json
```

---

## ⚙️ Installation & Setup

### 1. Prerequisites

Make sure you have installed:

- Node.js (v14 or above)
- npm or yarn
- MySQL Server
- Git

### 2. Clone the Repository

```bash
git clone <your-repository-url>
cd HireMe
```

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd backend
npm install
```

### 4. Database Configuration

Start MySQL:

```bash
mysql -u root -p
```

Create the database and tables using the provided SQL schema:

```bash
mysql -u root -p < database_schema.sql
```

If required, run the foreign key update script:

```bash
mysql -u root -p hireme_db < update_fks.sql
```

### 5. Configure Environment Variables

Create a `.env` file inside the backend directory:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=hireme_db
PORT=5000
JWT_SECRET=your_super_secret_jwt_key
CORS_ORIGIN=http://localhost:5173,http://localhost:5174
```

Create a `.env` file inside the frontend directory:

```env
VITE_API_URL=http://localhost:5000/api
```

### 6. Start Backend Server

```bash
npm run dev
```

Or:

```bash
npm start
```

Backend server:

```text
http://localhost:5000
```

### 7. Start Frontend Server

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend application:

```text
http://localhost:5173
```

---

## 🔗 API Endpoints

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register/worker` | Register a worker |
| POST | `/api/auth/register/employer` | Register an employer |
| POST | `/api/auth/login` | User login |
| GET | `/api/auth/me` | Get authenticated user |
| POST | `/api/auth/logout` | User logout |

### Worker APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/worker/profile` | Get worker profile |
| PUT | `/api/worker/profile` | Update worker profile |
| PUT | `/api/worker/location` | Update GPS location |
| GET | `/api/worker/jobs/nearby` | Find nearby jobs |
| POST | `/api/worker/jobs/:jobId/apply` | Apply for a job |
| GET | `/api/worker/applications` | View applications |
| GET | `/api/worker/requests` | View hiring requests |
| PUT | `/api/worker/requests/:requestId` | Accept or reject requests |

### Employer APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/employer/profile` | Get employer profile |
| PUT | `/api/employer/location` | Update business location |
| POST | `/api/employer/jobs` | Create a job listing |
| GET | `/api/employer/jobs` | View posted jobs |
| PUT | `/api/employer/jobs/:jobId/close` | Close a job |
| GET | `/api/employer/jobs/:jobId/applications` | View applications |
| PUT | `/api/employer/applications/:applicationId` | Manage applications |
| GET | `/api/employer/workers/nearby` | Find nearby workers |
| POST | `/api/employer/hire` | Send hiring request |
| GET | `/api/employer/hiring-requests` | View hiring requests |
| GET | `/api/employer/hired` | View hired workers |
| PUT | `/api/employer/hire/status` | Update assignment status |
| POST | `/api/employer/rate/:workerId` | Rate a worker |

**Note:** Worker and employer APIs are protected and require JWT authentication.

---

## 🗄️ Database Design

The application uses MySQL with eight main tables:

| Table | Purpose |
|---|---|
| users | Stores user credentials and roles |
| workers | Stores worker information |
| employers | Stores employer information |
| jobs | Stores job listings |
| job_applications | Manages job applications |
| hiring_requests | Stores direct hiring requests |
| worker_assignments | Tracks worker assignments |
| ratings | Stores employer feedback and ratings |

The database includes indexing to support efficient location-based queries and improve application performance.

---

## 🔐 Security Features

- **Password Hashing:** Secure password storage using bcryptjs with 10 salt rounds.
- **JWT Authentication:** Token-based user authentication.
- **Role-Based Access Control:** Separate worker and employer permissions.
- **CORS Protection:** Controlled cross-origin access.
- **SQL Injection Prevention:** Parameterized SQL queries.
- **Input Validation:** Joi validation schemas and frontend form validation.
- **Protected Routes:** Authentication middleware for restricted APIs.

---

## 🎨 UI Color Scheme

| Color | Hex Code |
|---|---|
| Primary Navy | `#0f1270` |
| Navy Dark | `#1a1fa8` |
| Navy Medium | `#2d35aa` |
| White | `#ffffff` |
| Light Background | `#f5f7fb` |

---

## ✅ Completed Features

- Automatic location updates using the browser Geolocation API.
- Graceful handling of location permissions.
- Centralized toast notifications using React Toastify.
- Interactive custom StarRating component.
- Improved application details and status-based UI styling.
- Hired worker assignment management.
- Complete and cancel assignment functionality.
- Prompt-based worker rating workflow.

---

## 🚀 Future Enhancements

- Online payment integration.
- In-app messaging and notifications.
- Advanced analytics dashboard.
- Mobile application using React Native.
- Real-time notifications using Socket.io.
- Email notifications.
- Worker portfolio and gallery.
- Skill verification system.

---

## 🐛 Troubleshooting

### Database Connection Issues

- Verify that MySQL Server is running.
- Check database credentials in the `.env` file.
- Ensure the database and tables are created.
- Check database permissions.

### CORS Errors

- Verify the `CORS_ORIGIN` configuration.
- Make sure the frontend URL matches the allowed origin.
- Restart the backend after environment changes.

### JWT Token Expiration

- Clear the stored authentication token.
- Log in again to generate a new token.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch to GitHub.
5. Submit a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 📬 Support

For issues, suggestions, or questions, contact:

**Email:** saurabh.kumar712731@gmail.com

---

<p align="center">
  Made with ❤️ using React, Node.js, Express.js and MySQL.
</p>

**HireMe – Connecting Skills with Opportunities.**
