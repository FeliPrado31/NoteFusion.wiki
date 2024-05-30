### Endpoints de la Aplicación NoteFusion

#### 1. Registro de Usuario
- **Endpoint:** `/api/register`
- **Método:** POST
- **Descripción:** Registra un nuevo usuario en el sistema.
- **Request Body:**
  ```json
  {
    "email": "user@example.com",
    "password": "password123"
  }
  ```
- **Respuesta Exitosa:**
  ```json
  {
    "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjFlOWdkazcifQ...",
    "refreshToken": "ABCXYZ123",
    "expiresIn": "3600"
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 400,
      "message": "EMAIL_EXISTS",
      "errors": [
        {
          "message": "The email address is already in use by another account.",
          "domain": "global",
          "reason": "invalid"
        }
      ]
    }
  }
  ```

#### 2. Autenticación de Usuario
- **Endpoint:** `/api/auth`
- **Método:** POST
- **Descripción:** Autentica a un usuario en el sistema.
- **Request Body:**
  ```json
  {
    "email": "user@example.com",
    "password": "password123"
  }
  ```
- **Respuesta Exitosa:**
  ```json
  {
    "idToken": "eyJhbGciOiJSUzI1NiIsImtpZCI6IjFlOWdkazcifQ...",
    "refreshToken": "ABCXYZ123",
    "expiresIn": "3600"
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 400,
      "message": "INVALID_EMAIL",
      "errors": [
        {
          "message": "Invalid email address.",
          "domain": "global",
          "reason": "invalid"
        }
      ]
    }
  }
  ```

#### 3. Operaciones CRUD de Notas
- **Endpoint:** `/api/notes`
- **Método:** GET, POST, PUT, DELETE
- **Descripción:** Gestiona las notas de los usuarios en el sistema.
- **Request Body (POST/PUT):**
  ```json
  {
    "title": "Note Title",
    "content": "Note Content",
    "tags": ["tag1", "tag2"]
  }
  ```
- **Respuesta Exitosa:**
  ```json
  {
    "id": "noteId",
    "title": "Note Title",
    "content": "Note Content",
    "tags": ["tag1", "tag2"]
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 500,
      "message": "Error creating note."
    }
  }
  ```

#### 4. Organización de Notas
- **Endpoint:** `/api/notes/organize`
- **Método:** POST
- **Descripción:** Organiza las notas de un usuario en carpetas y etiquetas.
- **Request Body:**
  ```json
  {
    "folderId": "folderId",
    "notes": ["noteId1", "noteId2"]
  }
  ```
- **Respuesta Exitosa:**
  ```json
  {
    "folderId": "folderId",
    "notes": ["noteId1", "noteId2"]
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 500,
      "message": "Error organizing notes."
    }
  }
  ```

#### 5. Búsqueda de Notas
- **Endpoint:** `/api/notes/search`
- **Método:** GET
- **Descripción:** Busca notas en el sistema.
- **Query Parameters:**
  - `query`: String para buscar
- **Respuesta Exitosa:**
  ```json
  {
    "notes": [
      {
        "id": "noteId",
        "title": "Note Title",
        "content": "Note Content",
        "tags": ["tag1", "tag2"]
      }
    ]
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 500,
      "message": "Error searching for notes."
    }
  }
  ```

#### 6. Notas de un Usuario
- **Endpoint:** `/api/notes/user`
- **Método:** GET
- **Descripción:** Obtiene las notas de un usuario.
- **Query Parameters:**
  - `userId`: Id del usuario
- **Respuesta Exitosa:**
  ```json
  {
    "notes": [
      {
        "id": "noteId",
        "title": "Note Title",
        "content": "Note Content",
        "tags": ["tag1", "tag2"]
      }
    ]
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 500,
      "message": "Error retrieving notes."
    }
  }
  ```

#### 7. Notas de un Folder
- **Endpoint:** `/api/notes/folder`
- **Método:** GET
- **Descripción:** Obtiene las notas de un folder.
- **Query Parameters:**
  - `folderId`: Id del folder
- **Respuesta Exitosa:**
  ```json
  {
    "notes": [
      {
        "id": "noteId",
        "title": "Note Title",
        "content": "Note Content",
        "tags": ["tag1", "tag2"]
      }
    ]
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 500,
      "message": "Error retrieving notes."
    }
  }
  ```

#### 8. Notas de un Tag
- **Endpoint:** `/api/notes/tag`
- **Método:** GET
- **Descripción:** Obtiene las notas de un tag.
- **Query Parameters:**
  - `tagId`: Id del tag
- **Respuesta Exitosa:**
  ```json
  {
    "notes": [
      {
        "id": "noteId",
        "title": "Note Title",
        "content": "Note Content",
        "tags": ["tag1", "tag2"]
      }
    ]
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 500,
      "message": "Error retrieving notes."
    }
  }
  ```

#### 9. Notas de un Folder
- **Endpoint:** `/api/notes/folder`
- **Método:** GET
- **Descripción:** Obtiene las notas de un folder.
- **Query Parameters:**
  - `folderId`: Id del folder
- **Respuesta Exitosa:**
  ```json
  {
    "notes": [
      {
        "id": "noteId",
        "title": "Note Title",
        "content": "Note Content",
        "tags": ["tag1", "tag2"]
      }
    ]
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 500,
      "message": "Error retrieving notes."
    }
  }
  ```

#### 10. Notas de un Tag
- **Endpoint:** `/api/notes/tag`
- **Método:** GET
- **Descripción:** Obtiene las notas de un tag.
- **Query Parameters:**
  - `tagId`: Id del tag
- **Respuesta Exitosa:**
  ```json
  {
    "notes": [
      {
        "id": "noteId",
        "title": "Note Title",
        "content": "Note Content",
        "tags": ["tag1", "tag2"]
      }
    ]
  }
  ```
- **Respuesta de Error:**
  ```json
  {
    "error": {
      "code": 500,
      "message": "Error retrieving notes."
    }
  }
  ```

Estos son los endpoints que debería tener la aplicación NoteFusion.
