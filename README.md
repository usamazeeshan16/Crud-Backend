# MERN CRUD Backend

Backend for a MERN stack CRUD application. Provides RESTful APIs for user management and other entities.

## Features
- Create, Read, Update, Delete (CRUD) APIs
- RESTful architecture
- MongoDB with Mongoose
- Environment-based configuration

## Project Structure
```

Crud-Backend/
│
├── models/          # Mongoose schemas
├── routes/          # API route handlers
├── server.js        # Entry point
├── package.json     # Dependencies & scripts
├── package-lock.json
├── .env             # Environment variables (not committed)
└── README.md

````

## Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/usamazeeshan16/Crud-Backend.git
cd Crud-Backend
````

2. **Install dependencies**

```bash
npm install
```

3. **Create `.env` file** in root

```env
PORT=5000
MONGO_URI=<your-mongodb-connection-string>
```

4. **Start the server**

```bash
npm run dev   # Development with nodemon
npm start     # Production
```

5. **API Endpoints**

* `POST /create` – Create a new user
* `GET /` – Get all users
* `PUT /update/:id` – Update user by ID
* `DELETE /delete/:id` – Delete user by ID

> Adjust routes according to your `routes/` folder structure.

## Author

**Usama Zeeshan** – [GitHub](https://github.com/usamazeeshan16)
