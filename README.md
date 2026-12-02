# API REST - Gestión de Películas (`api-utn-films`)

Trabajo Práctico Integrador desarrollado con **Node.js**, **Express**, **MongoDB** y **Mongoose**. Permite gestionar un catálogo de películas mediante operaciones CRUD completas, filtrado avanzado, validación de datos con **Zod** y autenticación de usuarios mediante **JWT (JSON Web Tokens)**.

---

## Requisitos Previos

* **Node.js** (v18 o superior recomendado)
* **MongoDB** ejecutándose localmente o una instancia en **MongoDB Atlas**

---

## Instalación y Configuración


1. **Instalar las dependencias:**
   ```bash
   npm install
   ```

2. **Configurar las variables de entorno:**
   Crea un archivo `.env` en la raíz del proyecto tomando como base `.env.example`:
   ```bash
   cp .env.example .env
   ```
   Completa los valores correspondientes en `.env`:
   ```env
   PORT=3000
   URI_LOCAL_DB=mongodb://localhost:27017/api_utn_films
   JWT_SECRET=clave_secreta_super_segura_cambiar_en_produccion
   GMAIL_USER=tu_correo@gmail.com
   GMAIL_PASS=tu_contrasena_de_aplicacion
   ```
   *(Nota: `GMAIL_USER` y `GMAIL_PASS` son opcionales y se utilizan únicamente para el envío de alertas de errores internos).*

3. **Ejecutar el servidor:**
   * **Modo desarrollo (con recarga automática):**
     ```bash
     npm run dev
     ```
   * **Modo producción:**
     ```bash
     npm start
     ```

El servidor quedará escuchando en `http://localhost:3000`.

---

## Estructura del Proyecto

```text
api-utn-films/
├── public/
│   └── index.html                  # Interfaz opcional de prueba
├── src/
│   ├── config/
│   │   └── connectMongoDb.js       # Conexión a MongoDB con Mongoose
│   ├── constants/
│   │   └── index.js                # Mensajes HTTP centralizados
│   ├── controllers/
│   │   ├── filmsControllers.js     # Lógica CRUD y filtrado de películas
│   │   └── usersControllers.js     # Registro, login y listado de usuarios
│   ├── middleware/
│   │   └── authMiddleware.js       # Verificación de token JWT
│   ├── models/
│   │   ├── filmModel.js            # Esquema Mongoose de Película
│   │   └── userModel.js            # Esquema Mongoose de Usuario
│   ├── routes/
│   │   ├── filmsRouter.js          # Rutas /films
│   │   └── usersRouter.js          # Rutas /users
│   ├── utils/
│   │   └── index.js                # Formateadores de respuestas JSON
│   ├── validators/
│   │   ├── filmValidators.js       # Esquemas de validación Zod para películas
│   │   └── userValidators.js       # Esquemas de validación Zod para usuarios
│   └── index.js                    # Punto de entrada de la aplicación
├── .env.example                    # Plantilla de variables de entorno
├── .gitignore                      # Archivos ignorados por Git
├── package.json                    # Dependencias y scripts
└── README.md                       # Documentación del proyecto
```

---

## Documentación de Endpoints

### Estado del Servidor
* **`GET /`**: Verifica que la API esté operativa.

### Usuarios y Autenticación (`/users`)

| Método | Ruta | Auth | Descripción |
| :--- | :--- | :---: | :--- |
| `POST` | `/users/register` | No | Registra un nuevo usuario (`name`, `email`, `password`). |
| `POST` | `/users/login` | No | Inicia sesión y devuelve un token JWT válido por 1 hora. |
| `GET` | `/users` | No | Lista los usuarios registrados (sin exponer contraseñas). |

**Ejemplo de cuerpo para `POST /users/register`:**
```json
{
  "name": "Juan Pérez",
  "email": "juan@example.com",
  "password": "password123"
}
```

**Ejemplo de cuerpo para `POST /users/login`:**
```json
{
  "email": "juan@example.com",
  "password": "password123"
}
```

---

### Películas (`/films`) — *Rutas protegidas con JWT*

Todas las peticiones a `/films` requieren enviar el token obtenido en el login dentro de los headers:
`Authorization: Bearer <TU_TOKEN_JWT>`

| Método | Ruta | Auth | Descripción |
| :--- | :--- | :---: | :--- |
| `GET` | `/films` | Sí | Obtiene todas las películas almacenadas. |
| `GET` | `/films/search` | Sí | Filtra películas por query params (`title`, `genre`, `year`, `yearFrom`, `yearTo`, `results`, `offset`). |
| `POST` | `/films` | Sí | Crea una nueva película. |
| `PATCH` | `/films/:id` | Sí | Actualiza parcialmente una película por su ID de MongoDB. |
| `DELETE` | `/films/:id` | Sí | Elimina una película por su ID de MongoDB. |

**Ejemplo de cuerpo para `POST /films`:**
```json
{
  "title": "Inception",
  "year": 2010,
  "genre": "ciencia ficción"
}
```
*(Géneros válidos: `ciencia ficción`, `drama`, `acción`, `crimen`, `romance`, `aventura`, `fantasía`, `thriller`, `musical`, `comedia`, `terror`, `animación`).*
