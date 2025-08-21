## How to use Docker 

1. Install Docker Desktop [Download Here](http://docker.com/products/docker-desktop/)

***

2. Clone this Backend Repository
* Create a folder, open it in VS code, open terminal and run this.

```bash

git clone https://github.com/ArrowMupas/Flux-Backend.git .

```

***

3. In the root of the project folder create a file named .env, and put this inside it

```env

DB_HOST=localhost
DB_USER=root
DB_PASS=arrow
DB_NAME=sauce
DB_PORT=3306
PORT=3000
NODE_ENV=development
FRONTEND=http://localhost:5173
SECRET_KEY=blizzard

```

***

4. In the terminal write this to build the backend

```bash

docker-compose up -d --build

```

If everything worked out then you're all goods.

User1234, Admin1234. This will be your username and password for viewing the _logged in_ pages

***

5. Here's some additional commands

* To stop the backend
```bash

docker-compose down

```

* To start the backend after being stopped
```bash

docker-compose up -d

```
* To restart only the backend 

> After editing backend JS files, nodemon inside Docker will automatically reload the server on save. No need to restart the container for small code changes.

```bash

docker-compose restart backend

```

* To rebuild everything ( sql change, package changes, js changes )
```bash
# Stop and remove all containers, networks, and volumes
docker-compose down -v

# Rebuild images and start containers fresh
docker-compose up -d --build

```