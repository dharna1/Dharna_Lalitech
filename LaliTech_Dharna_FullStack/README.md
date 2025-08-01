BACKEND(Server)
1. cd server
2. npm init -y
3. npm install express mongoose bcryptjs jsonwebtoken cors
4. npm install axios react-router-dom
5. npm install --save-dev nodemon
.env
6. PORT=3000
   MONGO_URI=mongodb://localhost:27017/lalitech
   JWT_SECRET=secretkey

Apis
Create User:POST
Api: localhost:3000/api/auth/register
Body: {
    "email": "ab11@gmail.com",
    "password": "hihihihi"
}

POST login
Api: localhost:3000/api/auth/login
Body: {
    "email": "ab11@gmail.com",
    "password": "hihihihi"
}

PRODUCTS
POST
localhost:3000/api/products
Body:{
    "name": "bowl",
    "price": 500,
    "category": "Utensils",
    "description": "bowl"
}

GET
localhost:3000/api/products

GET BY ID
localhost:3000/api/products/:id

PUT
localhost:3000/api/products/:id

DELETE
localhost:3000/api/products/:id

FRONTENT
1. cd clients
2. npx create-vite@latest client --template react
3. cd client
4. npm run dev
5. npm i axios



