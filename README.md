# Experiment 10

CRUD Operations on Database using Node.js + Express.js Backend.

## Objective
- Build REST APIs using Node.js and Express.js
- Connect backend with MongoDB
- Perform Create, Read, Update, and Delete operations
- Test APIs using Postman or browser
- Understand backend routing and controllers

## Tech Stack
- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman

## Project Structure
```text
experiment10/
├── server.js
├── models/
│   └── Student.js
├── routes/
│   └── studentRoutes.js
├── postman/
│   ├── Experiment10.postman_collection.json
│   └── Experiment10.postman_environment.json
├── package.json
└── README.md
```

## Setup
1. Install dependencies:

```bash
npm install
```

2. Start MongoDB locally.
3. Run the server:

```bash
npm run dev
```

The server starts on `http://localhost:5000` by default.

## Environment Variables
You can create a `.env` file if you want to use a custom MongoDB connection string:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/collegeDB
```

## API Endpoints
### Create Record
- `POST /api/students`

Request body:
```json
{
  "name": "Rahul",
  "email": "rahul@gmail.com",
  "course": "BCA"
}
```

### Read All Records
- `GET /api/students`

### Read Single Record
- `GET /api/students/:id`

### Update Record
- `PUT /api/students/:id`

Example body:
```json
{
  "name": "Rahul Sharma",
  "email": "rahul.sharma@gmail.com",
  "course": "BCA"
}
```

### Delete Record
- `DELETE /api/students/:id`

## Expected Output
- `Database Connected`
- `Server running on port 5000`

## API Testing in Postman
1. Start the server.
2. Use the endpoints above.
3. Confirm create, read, update, and delete responses.
4. Import the collection from [postman/Experiment10.postman_collection.json](postman/Experiment10.postman_collection.json) and the environment from [postman/Experiment10.postman_environment.json](postman/Experiment10.postman_environment.json).
5. Set `studentId` after creating a record, then use it for get-by-id, update, and delete requests.

## Notes for Submission
Attach screenshots for:
- MongoDB connected message
- Create record success
- Read all records output
- Update record success
- Delete record success
- Database collection view
