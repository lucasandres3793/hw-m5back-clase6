# Commits por API: internals de Git y contrato de create_file

Bases técnicas para que un agente de IA cree archivos en GitHub a través de un MCP server, sin conocer cómo funciona Git por dentro. Homework de la clase 6, Módulo 5 (Back), Henry.

## 1. Internals de Git

Git guarda cada cambio como objetos encadenados. Cada objeto se identifica con un SHA, un hash calculado a partir de su contenido: si cambia el contenido, cambia el SHA y es otro objeto.

| Objeto | Qué es | Apunta a | ¿Cambia? |
| --- | --- | --- | --- |
| **Blob** | El contenido literal de un archivo, sin nombre ni ruta | Nada | Inmutable |
| **Tree** | Una carpeta: lista de nombres, permisos y SHA de cada elemento | Blobs y otros trees | Inmutable |
| **Commit** | Una versión del proyecto: autor, fecha y mensaje | Un tree y su commit padre | Inmutable |
| **Ref** | Un nombre legible para un commit, como `heads/main` | Un commit | **Mutable** |

La jerarquía es: ref → commit → tree → blob.

**Por qué son la base de cualquier cambio**

- **Blob:** todo archivo nuevo o modificado necesita uno. Como no guarda el nombre, dos archivos con el mismo contenido comparten blob, y renombrar un archivo no crea otro.
- **Tree:** es donde el contenido recibe nombre y ubicación. Un blob que no figura en ningún tree no forma parte del proyecto.
- **Commit:** convierte un tree en historia, porque registra quién, cuándo, por qué y a partir de qué versión.
- **Ref:** es lo único que se mueve. Hasta que la rama no apunta al commit nuevo, el cambio no forma parte de ella.

## 2. Pipeline de 6 pasos

Todas las rutas empiezan con `/repos/{owner}/{repo}`.

| Paso | Objetivo | Endpoint | Input requerido | Output |
| --- | --- | --- | --- | --- |
| 1 | Obtener la ref de la rama | `GET /git/ref/heads/{branch}` | `branch`. Sin dependencias | `base_commit_sha` (`object.sha`) |
| 2 | Obtener el commit actual y su tree | `GET /git/commits/{base_commit_sha}` | `base_commit_sha` (paso 1) | `base_tree_sha` (`tree.sha`) |
| 3 | Crear el blob | `POST /git/blobs` | `content` y `encoding`. Sin dependencias | `blob_sha` |
| 4 | Crear el tree nuevo | `POST /git/trees` | `base_tree`: `base_tree_sha` (paso 2). En `tree`: `path`, `mode: "100644"`, `type: "blob"` y `sha`: `blob_sha` (paso 3) | `new_tree_sha` |
| 5 | Crear el commit | `POST /git/commits` | `message`, `tree`: `new_tree_sha` (paso 4) y `parents`: `[base_commit_sha]` (paso 1) | `new_commit_sha` |
| 6 | Mover la rama al commit nuevo | `PATCH /git/refs/heads/{branch}` | `sha`: `new_commit_sha` (paso 5) y `force: false` | La rama apunta a `new_commit_sha` |

**Puntos críticos**

- **`base_tree` (paso 4):** si se omite, el tree nuevo contiene solo el archivo enviado, y el commit figura como si se hubiera borrado el resto del proyecto.
- **`parents` (paso 5):** si se omite, el commit nace sin historia previa.
- **`force: false` (paso 6):** si otra persona actualizó la rama durante el proceso, GitHub rechaza el cambio en lugar de pisar su trabajo.
- **Fallas intermedias:** si algo falla entre los pasos 1 y 5, la rama queda igual que antes. Pueden quedar objetos sueltos, que ninguna rama usa.

## 3. Diagrama de dependencias

```mermaid
flowchart TD
  A["Paso 1: Get Ref"] -->|base_commit_sha| B["Paso 2: Get Commit"]
  B -->|base_tree_sha| D["Paso 4: Create Tree"]
  C["Paso 3: Create Blob"] -->|blob_sha| D
  D -->|new_tree_sha| E["Paso 5: Create Commit"]
  A -->|base_commit_sha como parent| E
  E -->|new_commit_sha| F["Paso 6: Update Ref"]
```

- El paso 3 no depende de los pasos 1 y 2, así que puede ejecutarse en paralelo con ellos.
- El paso 5 necesita dos datos: el tree del paso 4 y el commit del paso 1. Esta segunda flecha se agrega al diagrama de la consigna, porque sin ella el commit no queda unido a la historia.

## 4. Contrato de create_file

**Nombre:** `create_file`

**Descripción para el modelo:**

> Crea un archivo de texto nuevo en un repositorio de GitHub y lo guarda en un commit. Usar cuando el usuario pide agregar un archivo. No modifica archivos existentes: si la ruta ya está ocupada, devuelve FILE_ALREADY_EXISTS. Si no se conoce el repositorio exacto, llamar antes a list_repositories.

**Esquema de entrada:**

```json
{
  "type": "object",
  "properties": {
    "owner": {
      "type": "string",
      "minLength": 1,
      "description": "Usuario u organización dueña del repositorio. Ejemplo: octocat"
    },
    "repo": {
      "type": "string",
      "minLength": 1,
      "maxLength": 100,
      "description": "Nombre del repositorio, sin el owner. Ejemplo: hello-world"
    },
    "path": {
      "type": "string",
      "minLength": 1,
      "description": "Ruta del archivo desde la raíz, sin barra inicial. Ejemplo: docs/guia.md"
    },
    "content": {
      "type": "string",
      "description": "Contenido completo del archivo, en texto plano. No codificar en base64"
    },
    "message": {
      "type": "string",
      "minLength": 3,
      "description": "Mensaje del commit. Ejemplo: docs: agrega guía de instalación"
    },
    "branch": {
      "type": "string",
      "minLength": 1,
      "description": "Rama de destino; tiene que existir. Si se omite, se usa la rama por defecto del repositorio"
    }
  },
  "required": ["owner", "repo", "path", "content", "message"],
  "additionalProperties": false
}
```

**Respuesta exitosa:**

```json
{
  "ok": true,
  "data": {
    "path": "docs/guia.md",
    "branch": "main",
    "commit_sha": "<new_commit_sha>",
    "html_url": "<link al commit>"
  }
}
```

**Errores:** responden con la forma `{ "ok": false, "error": { "code", "message" } }`.

| Código | Cuándo ocurre | Qué tiene que hacer el agente |
| --- | --- | --- |
| `VALIDATION_ERROR` | El input no cumple el esquema o la ruta no está permitida | Corregir el dato y reintentar |
| `NOT_FOUND` | El repositorio o la rama no existen, o el token no tiene acceso | Verificar los nombres |
| `FILE_ALREADY_EXISTS` | Ya hay un archivo en esa ruta | Consultar al usuario |
| `BRANCH_CONFLICT` | La rama avanzó durante el proceso | Reintentar: el server vuelve a empezar desde el paso 1 |
| `FORBIDDEN` | El token no tiene permiso de escritura | Informar al usuario; reintentar no lo resuelve |

**Decisiones de diseño**

- **Los SHA no aparecen en la entrada.** El server los obtiene y los pasa de un paso a otro. Si dependieran del modelo, podría inventarlos o mezclarlos.
- **Crear y modificar son acciones distintas.** `create_file` nunca sobrescribe, así que un error del agente no puede reemplazar un archivo existente.
- **La ruta se valida en el server.** Se rechazan las rutas absolutas, las que contienen `..` y las que apuntan a `.git/` o a `.github/workflows/`. Un archivo en esta última carpeta podría ejecutar código en GitHub Actions.
- **El server nunca usa `force: true`,** y el esquema no ofrece esa opción al modelo.
