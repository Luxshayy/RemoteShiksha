# RemoteShiksha

A web-based learning platform for remote education, with a focus on students in rural areas. Teachers publish courses, lectures and quizzes and go live; students enroll, learn, ask doubts and get help from an AI teacher.

## Features

**Students**
- Browse and enroll in courses
- Read lectures and open attachments
- Attempt quizzes and view results
- Watch live classes and join the live chat
- Post and reply to doubts
- Ask the AI teacher for simple, step-by-step explanations

**Teachers**
- Create courses and manage lectures
- Upload lecture attachments (stored on Cloudinary)
- Create quizzes with a duration and questions
- Start and end YouTube live streams

**Admins**
- View platform statistics
- Manage users and courses

## Tech Stack

- **Backend:** Node.js, Express 5, Socket.IO
- **Database:** MongoDB with Mongoose
- **Frontend:** HTML, CSS and vanilla JavaScript
- **Auth:** JWT and bcryptjs
- **File storage:** Cloudinary (uploads handled by Multer)
- **AI:** Groq API (`llama-3.3-70b-versatile`)

## Getting Started

### Prerequisites

- Node.js 20.19 or later
- A MongoDB database (local or Atlas)
- A Cloudinary account
- A Groq API key

### Installation

```bash
git clone https://github.com/Luxshayy/RemoteShiksha.git
cd RemoteShiksha
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
GROQ_API_KEY=your_groq_api_key
PORT=5000
```

`PORT` is optional and defaults to `5000`.

### Run

```bash
node server.js
# or, with auto-reload
npx nodemon server.js
```

Open http://localhost:5000.

## Project Structure

```
├── server.js       # Express app, Socket.IO and database connection
├── config/         # Cloudinary and Multer setup
├── middleware/     # Authentication and role checks
├── models/         # Mongoose schemas
├── routes/         # REST API routes
└── frontend/       # Static HTML, CSS and JavaScript
```

## API Overview

| Base path      | Purpose                                      |
| -------------- | -------------------------------------------- |
| `/api/auth`    | Register and log in                          |
| `/api/course`  | Courses, enrollment and live stream controls |
| `/api/lecture` | Lectures and attachments                     |
| `/api/quiz`    | Quizzes, questions and submissions           |
| `/api/result`  | A student's quiz results                     |
| `/api/doubt`   | Doubts and replies                           |
| `/api/admin`   | Statistics, user and course management       |
| `/api/ai`      | AI teacher chat                              |

Apart from register and login, these routes expect an `Authorization: Bearer <token>` header. Tokens expire after one hour.

## Author

Lakshay Khandelwal: [GitHub](https://github.com/Luxshayy) · [LinkedIn](https://www.linkedin.com/in/lakshay-khandelwal-5208a3279/)
