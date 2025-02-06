
#### **3️⃣ API Documentation**

# 📡 API Documentation

This section documents all backend API routes.

## **🔑 Authentication Routes**
| Method | Endpoint       | Description             |
|--------|--------------|-------------------------|
| POST   | `/api/session` | Login a user           |
| DELETE | `/api/session` | Logout user            |
| POST   | `/api/users`   | Create a new user      |

## **🏠 Spot Routes**
| Method | Endpoint          | Description                      |
|--------|------------------|----------------------------------|
| GET    | `/api/spots`     | Get all spots                   |
| GET    | `/api/spots/:id` | Get a single spot by ID         |
| POST   | `/api/spots`     | Create a new spot (auth users)  |
| PUT    | `/api/spots/:id` | Update a spot (owner only)      |
| DELETE | `/api/spots/:id` | Delete a spot (owner only)      |

🔹 **Next:** [Frontend Architecture](./Frontend-Architecture)
