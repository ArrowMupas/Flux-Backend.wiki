## JWT Authentication

This project uses **JWT (JSON Web Tokens)** to handle user authentication. A token is required to access **protected routes**.

> ⚠️ Not all routes are protected yet to make testing easier.  
> For now, only the following **two routes** are secured using JWT:

```js
// Protected routes
router.get('/', verifyToken, userController.getUserProfile);
router.put('/', verifyToken, userController.updateUser);

```
---

### Step 1: Set Up Your `.env` File

Add the following line to your `.env` file:
> You can change `lupus` to any secret word or phrase you prefer — just make sure it’s long and secure.

```env
# Secret Key
SECRET_KEY=lupus

```
---
### Step 2: Logging In

When a user logs in with valid credentials, the backend returns a **JWT token** like this:


``` JSON
{
	"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6NywidXNlcm5hbWUiOiJBcnJvdyIsImVtYWlsIjoiYXJyb3dALmNvbSIsImlhdCI6MTc0NDk1OTk3MywiZXhwIjoxNzQ1MDQ2MzczfQ.3HUSxKiJbsFHxK0Gpl27IipiI_WLeeJGxgr9Zux8CXY"
}

```

---

### Step 3: Protected Route

If you try to access a protected route **without** a token or with an **invalid** one, you’ll get a 401 Unauthorized response like this:

```JSON
{
	"message": "Token is required"
}
```

---

### Step 4: Sending the Token

To access a protected route, **copy the token** you received during login and include it in the headers of your request:
In Insomnia, it looks like this:

> Look at very bottom, follow that format. Authorization and a Bearer then paste the token.

![image](https://github.com/user-attachments/assets/fa7abbec-7de0-44dc-ba29-038d6d4a667e)
