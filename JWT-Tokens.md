## 🔐 JWT Authentication

This project uses **JWT (JSON Web Tokens)** to handle user authentication. A token is required to access **protected routes**.

> ⚠️ Not all routes are protected yet to make testing easier.  
> For now, only the following **two routes** are secured using JWT:

```js
// Protected routes
router.get('/', verifyToken, userController.getUserProfile);
router.put('/', verifyToken, userController.updateUser);

```

### So how to do it? First go to your .env file and add this. The lupus part can be any word you want. 
![image](https://github.com/user-attachments/assets/07593e2d-cdce-4cdb-b7d0-b277eb153cb9)
### When a user login with the proper credentials the backend will return a token. 
![image](https://github.com/user-attachments/assets/021b371a-5bcf-4057-82d9-b891a3d4ae3e)
### Now when you try to access a protected route it will be 
![image](https://github.com/user-attachments/assets/bda3acd2-633c-42a5-b40c-913df6f2dee3)
### You need to copy that token on login and put it in insomnia in the headers of the protected route.
![image](https://github.com/user-attachments/assets/fa7abbec-7de0-44dc-ba29-038d6d4a667e)
