# SENATI Blog API
API REST para gestión de blog personal (autores y artículos).

## Tecnologías
- Node.js + Express
- MongoDB + Mongoose
- REST API

## Instalación
npm install
npm run dev
Variables de entorno (.env)
text
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/senati_blog
Endpoints
Autores (/api/authors)
Método	Endpoint	Descripción
GET	/api/authors	Listar autores
GET	/api/authors/:id	Obtener autor
POST	/api/authors	Crear autor
PUT	/api/authors/:id	Actualizar autor
DELETE	/api/authors/:id	Eliminar autor
Artículos (/api/posts)
Método	Endpoint	Descripción
GET	/api/posts	Listar artículos
GET	/api/posts/:id	Obtener artículo
GET	/api/posts/author/:authorId	Artículos por autor
POST	/api/posts	Crear artículo
PUT	/api/posts/:id	Actualizar artículo
DELETE	/api/posts/:id	Eliminar artículo
Ejemplos de peticiones
Crear autor
curl -X POST http://localhost:3000/api/authors \
  -H "Content-Type: application/json" \
  -d '{"name":"Gabriel García Márquez","email":"gabo@email.com","bio":"Escritor colombiano"}'
Crear artículo
curl -X POST http://localhost:3000/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Cien años de soledad","content":"Análisis de la obra...","author":"ID_DEL_AUTOR","tags":["literatura","realismo"]}'
Autor
Estudiante SENATI - Desarrollo Fullstack

---

##  CÓMO EJECUTAR EL PROYECTO

```bash
# 1. Entrar a la carpeta del proyecto
cd senati-blog-api

# 2. Instalar dependencias
npm install

# 3. Crear archivo .env (copiar el ejemplo de arriba)

# 4. Asegurar que MongoDB está corriendo
#    Windows: net start MongoDB
#    Linux: sudo systemctl start mongod

# 5. Ejecutar en modo desarrollo
npm run dev

# 6. Ver servidor corriendo
#    Deberías ver:
#    ✅ Conectado a MongoDB
#    Servidor corriendo en http://localhost:3000

 PRUEBAS CON POSTMAN
Prueba 1: Crear un autor (POST)
URL: http://localhost:3000/api/authors
Body (JSON):
json
{
  "name": "Gabriel García Márquez",
  "email": "gabo@email.com",
  "bio": "Escritor colombiano, premio Nobel 1982"
}
Respuesta esperada (201 Created):
json
{
  "success": true,
  "message": "Autor creado exitosamente",
  "data": {
    "_id": "67a8f3c2b4d5e6f7a8b9c0d1",
    "name": "Gabriel García Márquez",
    "email": "gabo@email.com",
    "bio": "Escritor colombiano, premio Nobel 1982",
    "createdAt": "2026-05-05T15:30:00.000Z",
    "updatedAt": "2026-05-05T15:30:00.000Z"
  }
}
GUARDA EL _id del autor → Lo necesitarás para crear artículos.

Prueba 2: Listar autores (GET)
URL: http://localhost:3000/api/authors
Respuesta esperada:
json
{
  "success": true,
  "count": 1,
  "data": [
    {
      "_id": "67a8f3c2b4d5e6f7a8b9c0d1",
      "name": "Gabriel García Márquez",
      "email": "gabo@email.com",
      "bio": "Escritor colombiano, premio Nobel 1982",
      "createdAt": "2026-05-05T15:30:00.000Z",
      "updatedAt": "2026-05-05T15:30:00.000Z"
    }
  ]
}

Prueba 3: Crear un artículo (POST)
URL: http://localhost:3000/api/posts
Body (JSON): (Reemplaza ID_DEL_AUTOR con el ID que guardaste)
json
{
  "title": "Análisis de Cien años de soledad",
  "content": "Cien años de soledad es una obra maestra del realismo mágico... (contenido extenso)",
  "author": "ID_DEL_AUTOR",
  "tags": ["literatura", "realismo mágico", "García Márquez"]
}
Respuesta esperada (201 Created):
json
{
  "success": true,
  "message": "Artículo creado exitosamente",
  "data": {
    "_id": "67a8f4d3e5f6a7b8c9d0e1f2",
    "title": "Análisis de Cien años de soledad",
    "content": "Cien años de soledad es una obra maestra...",
    "author": {
      "_id": "67a8f3c2b4d5e6f7a8b9c0d1",
      "name": "Gabriel García Márquez",
      "email": "gabo@email.com"
    },
    "tags": ["literatura", "realismo mágico", "García Márquez"],
    "createdAt": "2026-05-05T15:35:00.000Z",
    "updatedAt": "2026-05-05T15:35:00.000Z"
  }
}

Prueba 4: Listar artículos (GET)
URL: http://localhost:3000/api/posts
Respuesta esperada:
json
{
  "success": true,
  "count": 1,
  "data": [
    {
      "_id": "67a8f4d3e5f6a7b8c9d0e1f2",
      "title": "Análisis de Cien años de soledad",
      "content": "Cien años de soledad es una obra maestra...",
      "author": {
        "_id": "67a8f3c2b4d5e6f7a8b9c0d1",
        "name": "Gabriel García Márquez",
        "email": "gabo@email.com"
      },
      "tags": ["literatura", "realismo mágico", "García Márquez"],
      "createdAt": "2026-05-05T15:35:00.000Z",
      "updatedAt": "2026-05-05T15:35:00.000Z"
    }
  ]
}
Prueba 5: Filtrar artículos por autor (GET)
URL: http://localhost:3000/api/posts/author/ID_DEL_AUTOR
Respuesta esperada:
json
{
  "success": true,
  "author": {
    "id": "67a8f3c2b4d5e6f7a8b9c0d1",
    "name": "Gabriel García Márquez"
  },
  "count": 1,
  "data": [...]
}

Prueba 6: Actualizar artículo (PUT)
URL: http://localhost:3000/api/posts/ID_DEL_ARTICULO
Body (JSON):
json
{
  "title": "Análisis profundo de Cien años de soledad",
  "tags": ["literatura", "realismo mágico", "Nobel"]
}

Prueba 7: Eliminar artículo (DELETE)
URL: http://localhost:3000/api/posts/ID_DEL_ARTICULO
Respuesta esperada:
json
{
  "success": true,
  "message": "Artículo eliminado correctamente"
}

RESULTADO DEL PROYECTO
Servidor funcionando:
Conectado a MongoDB
Servidor corriendo en http://localhost:3000

