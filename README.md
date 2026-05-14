# Backend Architecture & File Structure Guide

A beginner-friendly and scalable guide to building a clean Node.js + Express backend architecture. This document explains the recommended project structure, purpose of each folder, and the ideal sequence for building a backend application. 

---

# 📁 Recommended Project Structure

```txt
Project/
│
├── package.json
├── .env
├── .gitignore
├── server.js
│
└── src/
    ├── app.js
    │
    ├── config/
    │
    ├── services/
    │   └── db/
    │
    ├── models/
    │   └── schema/
    │
    ├── routes/
    │
    ├── controllers/
    │
    ├── middleware/
    │
    ├── utils/
    │
    ├── validators/
    │
    ├── constants/
    │
    └── helpers/
```

---

# 🚀 Backend Development Flow (Step-by-Step)

The ideal order for creating and structuring your backend application.

---

# 1. `server.js`

`server.js` is the main entry point of your backend application.

## Responsibilities

* Start the Express server
* Connect the database
* Connect the app with the server
* Listen on a specific port

---

## Example

```javascript
import app from "./src/app.js";
import connectDB from "./src/services/db/index.js";
import config from "./src/config/index.js";

connectDB()
  .then(() => {
    app.listen(config.PORT, () => {
      console.log(`Server running on port ${config.PORT}`);
    });
  })
  .catch((error) => {
    console.log("Database connection failed:", error);
  });
```

---

# 2. `services/db`

This folder contains all database connection logic.

## Responsibilities

* Connect backend to database
* Export reusable database connection setup
* Handle database connection errors

---

## Example

```javascript
import mongoose from "mongoose";
import config from "../../config/index.js";

const connectDB = async () => {
  try {
    const connectionInstance = await mongoose.connect(
      config.MONGODB_URL
    );

    console.log(
      `MongoDB connected: ${connectionInstance.connection.host}`
    );
  } catch (error) {
    console.log("MongoDB connection error:", error);
    process.exit(1);
  }
};

export default connectDB;
```

---

# 3. `config`

Centralized configuration management.

## Responsibilities

Store all commonly used environment variables in one place.

---

## Example

```javascript
const config = {
  PORT: process.env.PORT,
  MONGODB_URL: process.env.MONGODB_URL,
  CLIENT_URL: process.env.CLIENT_URL,

  ACCESS_TOKEN_SECRET: process.env.ACCESS_TOKEN_SECRET,
  ACCESS_TOKEN_EXPIRY: process.env.ACCESS_TOKEN_EXPIRY,

  REFRESH_TOKEN_SECRET: process.env.REFRESH_TOKEN_SECRET,
  REFRESH_TOKEN_EXPIRY: process.env.REFRESH_TOKEN_EXPIRY,
};

export default config;
```

---

# 4. `.env`

The `.env` file stores all sensitive environment variables.

## Responsibilities

* Database URLs
* JWT secrets
* API keys
* Client URLs
* Port configurations

---

## Example

```env
PORT=8000

MONGODB_URL=mongodb://localhost:27017/myapp

CLIENT_URL=http://localhost:3000

ACCESS_TOKEN_SECRET=yourAccessTokenSecret
ACCESS_TOKEN_EXPIRY=1d

REFRESH_TOKEN_SECRET=yourRefreshTokenSecret
REFRESH_TOKEN_EXPIRY=7d
```

---

# ⚠️ Important Security Note

Never push your `.env` file to GitHub.

Always add it to `.gitignore`.

---

# 5. `app.js`

This file initializes and configures your Express application.

## Responsibilities

* Initialize Express app
* Configure middleware
* Configure CORS
* Register routes
* Register global error handler

---

## Example

```javascript
import express from "express";
import cors from "cors";

import userRoutes from "./routes/user.routes.js";
import errorHandler from "./middleware/errorHandler.js";

const app = express();

app.use(
  cors({
    origin: process.env.CLIENT_URL,
    credentials: true,
  })
);

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Routes
app.use("/api/v1/users", userRoutes);

// Global Error Handler
app.use(errorHandler);

export default app;
```

---

# 6. `models/schema`

This folder contains all database schemas and models.

## Responsibilities

* Define database structure
* Create collections/models
* Add validation rules

---

## Example

```javascript
import mongoose, { Schema } from "mongoose";

const userSchema = new Schema(
  {
    name: {
      type: String,
      required: true,
    },

    email: {
      type: String,
      required: true,
      unique: true,
    },
  },
  {
    timestamps: true,
  }
);

export const User = mongoose.model("User", userSchema);
```

---

# 7. `utils`

Reusable helper functions shared across the application.

---

# Common Utility Files

---

## `ApiError`

Used to standardize API errors across the codebase.

### Example

```javascript
class ApiError extends Error {
  constructor(
    statusCode,
    message = "Something went wrong",
    errors = [],
    stack = ""
  ) {
    super(message);

    this.statusCode = statusCode;
    this.success = false;
    this.message = message;
    this.errors = errors;
    this.data = null;

    if (stack) {
      this.stack = stack;
    } else {
      Error.captureStackTrace(this, this.constructor);
    }
  }
}

export default ApiError;
```

---

## `ApiResponse`

Used for standardized API responses.

### Example

```javascript
class ApiResponse {
  constructor(statusCode, data, message = "Success") {
    this.statusCode = statusCode;
    this.data = data;
    this.message = message;
    this.success = statusCode < 400;
  }
}

export default ApiResponse;
```

---

## `asyncHandler`

Eliminates repetitive `try-catch` blocks in async controllers.

### Example

```javascript
const asyncHandler = (requestHandler) => {
  return (req, res, next) => {
    Promise.resolve(
      requestHandler(req, res, next)
    ).catch(next);
  };
};

export default asyncHandler;
```

---

# 8. `middleware`

This folder contains all middleware functions.

---

# Common Middleware

---

## `authMiddleware`

JWT verification and route protection middleware.

## Responsibilities

* Verify JWT token
* Protect private routes
* Attach authenticated user to `req.user`

---

## Example

```javascript
import jwt from "jsonwebtoken";

const authMiddleware = (req, res, next) => {
  try {
    const token =
      req.cookies?.accessToken ||
      req.header("Authorization")?.replace("Bearer ", "");

    if (!token) {
      return res.status(401).json({
        message: "Unauthorized request",
      });
    }

    const decodedToken = jwt.verify(
      token,
      process.env.ACCESS_TOKEN_SECRET
    );

    req.user = decodedToken;

    next();
  } catch (error) {
    return res.status(401).json({
      message: "Invalid token",
    });
  }
};

export default authMiddleware;
```

---

## `errorHandler`

Global Express error handling middleware.

## Responsibilities

* Catch application errors
* Send clean standardized JSON responses

---

## Example

```javascript
const errorHandler = (err, req, res, next) => {
  res.status(err.statusCode || 500).json({
    success: false,
    message: err.message || "Internal Server Error",
    errors: err.errors || [],
  });
};

export default errorHandler;
```

---

# ✅ Backend Foundation Complete

Once you complete:

* Server setup
* Database connection
* Config management
* Middleware setup
* Utility functions

Your backend foundation is ready.

Now you can start implementing the business logic layer.

---

# 9. `controllers`

Controllers contain the core business logic of the application.

## Responsibilities

* Handle requests and responses
* Perform database operations
* Implement authentication logic
* Handle validations
* Coordinate services and utilities

---

## Example

```javascript
import asyncHandler from "../utils/asyncHandler.js";
import ApiResponse from "../utils/ApiResponse.js";
import { User } from "../models/schema/user.schema.js";

const registerUser = asyncHandler(async (req, res) => {
  const { name, email } = req.body;

  const user = await User.create({
    name,
    email,
  });

  return res.status(201).json(
    new ApiResponse(
      201,
      user,
      "User registered successfully"
    )
  );
});

export { registerUser };
```

---

# 10. `routes`

This folder manages all API routes.

## Responsibilities

* Store all application routes
* Separate public and private routes
* Connect controllers to endpoints

---

## Example

```javascript
import express from "express";
import { registerUser } from "../controllers/user.controller.js";

const router = express.Router();

router.post("/register", registerUser);

export default router;
```

---

# 🧠 Recommended Advanced Folders

As your application grows, you can introduce more scalable architecture layers.

```txt
src/
├── validators/
├── constants/
├── helpers/
├── repositories/
├── services/business/
├── sockets/
├── queues/
├── jobs/
```

---

# ✅ Backend Best Practices

* Keep controllers lightweight
* Move business logic to services
* Use centralized error handling
* Validate all incoming data
* Never expose secrets
* Use environment variables properly
* Avoid repeating reusable logic
* Use async handlers for async routes
* Structure code for scalability

---

# 🏁 Request Flow Architecture

```txt
Client Request
      ↓
Routes
      ↓
Middleware
      ↓
Controller
      ↓
Service Layer / Database
      ↓
Response
```

---

# ⚡ Recommended Tech Stack

| Layer          | Recommendation |
| -------------- | -------------- |
| Runtime        | Node.js        |
| Framework      | Express.js     |
| Database       | MongoDB        |
| ODM            | Mongoose       |
| Authentication | JWT            |
| Validation     | Zod / Joi      |
| Environment    | dotenv         |
| Security       | bcrypt         |

---

# 🎯 Goal of This Architecture

This architecture is designed to build applications that are:

* Scalable
* Maintainable
* Clean
* Reusable
* Production-ready
* Easy to understand for beginners and teams
