#### 1. **Colección de Usuarios**
- **Documentos:**
  - **ID de Usuario**
    - `email`: Correo electrónico del usuario
    - `name`: Nombre del usuario
    - `created_at`: Fecha de creación del usuario
    - `updated_at`: Fecha de última actualización del usuario

#### 2. **Colección de Notas**
- **Documentos:**
  - **ID de Nota**
    - `title`: Título de la nota
    - `content`: Contenido de la nota
    - `tags`: Array de etiquetas asociadas con la nota
    - `user_id`: ID del usuario que creó la nota
    - `created_at`: Fecha de creación de la nota
    - `updated_at`: Fecha de última actualización de la nota

#### 3. **Colección de Carpetas**
- **Documentos:**
  - **ID de Carpeta**
    - `name`: Nombre de la carpeta
    - `notes`: Array de IDs de notas que pertenecen a la carpeta
    - `user_id`: ID del usuario que creó la carpeta
    - `created_at`: Fecha de creación de la carpeta
    - `updated_at`: Fecha de última actualización de la carpeta

#### 4. **Colección de Etiquetas**
- **Documentos:**
  - **ID de Etiqueta**
    - `name`: Nombre de la etiqueta
    - `notes`: Array de IDs de notas que tienen la etiqueta
    - `user_id`: ID del usuario que creó la etiqueta
    - `created_at`: Fecha de creación de la etiqueta
    - `updated_at`: Fecha de última actualización de la etiqueta

