# JWT Auth Demo

REST API de autenticación con JWT, Express y MongoDB.

## Tecnologías

- Node.js + Express
- MongoDB Atlas + Mongoose
- JSON Web Tokens (jsonwebtoken)
- bcryptjs
- dotenv
- cookie-parser

## Estructura

```
jwt-auth-demo/
├── server.js
├── .env
├── config/
│   └── db.js
├── middleware/
│   └── auth.js
├── models/
│   └── user.js
└── routes/
    ├── auth.js
    └── profile.js
```

## Instalación

```bash
npm install
```

Crea un archivo `.env` en la raíz:

```
PORT=5000
MONGO_URI=mongodb+srv://<usuario>:<password>@cluster0.mongodb.net/auth?appName=Cluster0
JWT_SECRET=tu_clave_secreta
```

## Uso

```bash
# Producción
npm start

# Desarrollo (con recarga automática)
npm run dev
```

## Endpoints

### Registro

```
POST /api/auth/register
```

Body:
```json
{
  "username": "testuser",
  "email": "test@example.com",
  "password": "password123"
}
```

Respuesta:
```json
{ "message": "User created successfully" }
```

### Login

```
POST /api/auth/login
```

Body:
```json
{
  "email": "test@example.com",
  "password": "password123"
}
```

Respuesta:
```json
{ "token": "<jwt_token>" }
```

### Perfil (ruta protegida)

```
GET /api/profile/me
```

Header requerido:
```
Authorization: Bearer <jwt_token>
```

Respuesta:
```json
{
  "user": {
    "_id": "...",
    "username": "testuser",
    "email": "test@example.com"
  }
}
```

## Errores comunes

| Código | Mensaje | Causa |
|--------|---------|-------|
| 400 | User already exists | El email ya está registrado |
| 400 | Invalid credentials | Email o contraseña incorrectos |
| 401 | No token provided | Falta el header Authorization |
| 401 | Access token expired | El token expiró (15 min) |
| 401 | Invalid token | Token malformado o firma inválida |
