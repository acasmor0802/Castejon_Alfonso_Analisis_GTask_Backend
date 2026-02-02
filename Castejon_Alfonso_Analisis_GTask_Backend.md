# Analisis de un backend PHP sin framework (Proyecto GTask)

**Alumno:** Castejon, Alfonso
**Modulo:** Desarrollo Web en Entorno Servidor (DWES)

---

## Parte A — Mapa de arquitectura

### Flujo general de una peticion HTTP

```
Cliente HTTP
    |
    v
index.php (punto de entrada unico)
    |
    ├── session_start()
    ├── require archivos (Support, Database, Controllers)
    ├── apply_cors()          ← cabeceras CORS y preflight OPTIONS
    ├── carga config.php      ← configuracion de BD
    ├── new Database()        ← conexion PDO a PostgreSQL
    ├── new AuthController()
    ├── new TaskController()
    |
    ├── extrae $method y $path de $_SERVER
    ├── divide la ruta en segmentos: /api/{recurso}/{id}
    |
    ├── segun $resource y $method:
    │     ├── auth (register/login/logout/me) → AuthController
    │     └── tasks → require_auth() + TaskController
    |
    ├── Controller ejecuta logica + consultas PDO
    |
    └── json_response() / json_error() → respuesta JSON + exit
```

### Ficheros implicados

| Responsabilidad | Fichero |
|---|---|
| Punto de entrada y enrutado | `app/public/index.php` |
| Funciones auxiliares (CORS, JSON, auth) | `app/src/Support.php` |
| Conexion a base de datos | `app/src/Database.php` |
| Configuracion de BD | `app/config/config.php` |
| Logica de autenticacion | `app/src/Controllers/AuthController.php` |
| Logica de tareas (CRUD) | `app/src/Controllers/TaskController.php` |

### Formato de respuesta

Todas las respuestas son JSON (`Content-Type: application/json; charset=utf-8`). Se generan mediante dos funciones centralizadas en `Support.php`:

- `json_response($payload, $status)` — respuesta exitosa con codigo HTTP y payload libre.
- `json_error($message, $status, $extra)` — respuesta de error con la clave `"error"`.

Ambas funciones terminan la ejecucion con `exit`, lo que impide que se sigan procesando rutas posteriores.

---

## Parte B — Conexion a base de datos

### Donde se crea la conexion

La conexion se crea en `app/src/Database.php` (linea 9-28), dentro del constructor de la clase `Database`. Se instancia en `app/public/index.php:19`:

```php
$database = new Database($config['db']);
```

### Como se construye el DSN

En `Database.php:12-16`, el DSN se construye con `sprintf`:

```php
$dsn = sprintf(
    'pgsql:host=%s;port=%s;dbname=%s',
    $config['host'],
    $config['port'],
    $config['name']
);
```

Resultado ejemplo: `pgsql:host=db;port=5432;dbname=app`

### Como se obtienen los valores de configuracion

Los valores se leen en `app/config/config.php` (lineas 3-12) usando `getenv()` con valores por defecto:

| Variable de entorno | Valor por defecto | Parametro |
|---|---|---|
| `DB_HOST` | `'db'` | host |
| `DB_PORT` | `'5432'` | port |
| `DB_NAME` | `'app'` | name |
| `DB_USER` | `'user'` | user |
| `DB_PASSWORD` | `'password'` | password |

El fichero `config.php` retorna un array asociativo que se carga en `index.php:18`:

```php
$config = require __DIR__ . '/../config/config.php';
```

### Que ocurre si la conexion falla

El constructor de `Database` usa PDO con la opcion `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION` (linea 25). Si la conexion falla, PDO lanza una `PDOException`. Como no hay bloque `try/catch` en `Database.php` ni en `index.php`, la excepcion no se captura y PHP genera un error fatal (500 Internal Server Error), mostrando potencialmente informacion sensible si `display_errors` esta activo.

---

## Parte C — Enrutado y gestion de peticiones

### Como se distingue el metodo HTTP

En `index.php:24`:

```php
$method = $_SERVER['REQUEST_METHOD'] ?? 'GET';
```

Se lee directamente de la superglobal `$_SERVER`. Si no existe, se asume `GET` por defecto.

### Como se procesa la ruta

1. Se extrae la ruta con `parse_url()` y se elimina la barra final con `rtrim()` (`index.php:25-30`).
2. Se divide en segmentos con `explode('/', ...)` (`index.php:39`).
3. Se verifica que el primer segmento sea `api`; si no, se devuelve 404 (`index.php:41-43`).
4. Se extraen `$resource` (segundo segmento) y `$id` (tercer segmento, si existe) (`index.php:46-47`).

### Como se decide que controlador y metodo ejecutar

Se usan condicionales `if` en secuencia (`index.php:50-90`), comparando `$resource` y `$method`. No hay un sistema de router formal: la logica de enrutado es un conjunto de sentencias `if` encadenadas. Cada rama invoca un metodo del controlador correspondiente, que termina con `json_response()` + `exit`, por lo que las siguientes ramas no se ejecutan.

### Tabla de endpoints

| Endpoint | Metodo | Auth | Controller::metodo | Fichero:linea |
|---|---|---|---|---|
| `/` | GET | No | (vista HTML) | `index.php:33` |
| `/api/register` | POST | No | `AuthController::register` | `index.php:50` |
| `/api/login` | POST | No | `AuthController::login` | `index.php:54` |
| `/api/logout` | POST | No* | `AuthController::logout` | `index.php:58` |
| `/api/me` | GET | Si** | `AuthController::me` | `index.php:62` |
| `/api/tasks` | GET | Si | `TaskController::index` | `index.php:71` |
| `/api/tasks` | POST | Si | `TaskController::create` | `index.php:75` |
| `/api/tasks/{id}` | GET | Si | `TaskController::show` | `index.php:79` |
| `/api/tasks/{id}` | PUT/PATCH | Si | `TaskController::update` | `index.php:83` |
| `/api/tasks/{id}` | DELETE | Si | `TaskController::delete` | `index.php:87` |

> \* `logout` no llama a `require_auth()` en el router, pero destruye la sesion activa.
> \** `me` llama a `require_auth()` internamente dentro del metodo (`AuthController.php:107`).

---

## Parte D — Validacion y control de tipos

### Validaciones en AuthController (registro)

| Campo | Validacion | Codigo HTTP | Fichero:linea |
|---|---|---|---|
| `name`, `email`, `password` | Obligatorios (no vacios) | 422 | `AuthController.php:21-23` |
| `name` | Maximo 100 caracteres (`mb_strlen`) | 422 | `AuthController.php:24-26` |
| `email` | Formato valido (`FILTER_VALIDATE_EMAIL`) | 422 | `AuthController.php:27-29` |
| `password` | Minimo 6 caracteres | 422 | `AuthController.php:30-32` |
| `email` | Unicidad (consulta a BD) | 409 | `AuthController.php:35-39` |

### Validaciones en AuthController (login)

| Campo | Validacion | Codigo HTTP | Fichero:linea |
|---|---|---|---|
| `email`, `password` | Obligatorios | 422 | `AuthController.php:69-71` |
| `email` | Formato valido | 422 | `AuthController.php:72-74` |
| Credenciales | email + password_verify | 401 | `AuthController.php:82-84` |

### Validaciones en TaskController (create)

| Campo | Validacion | Codigo HTTP | Fichero:linea |
|---|---|---|---|
| `title` | Obligatorio (no vacio) | 422 | `TaskController.php:51-53` |
| `title` | Maximo 200 caracteres | 422 | `TaskController.php:54-56` |
| `description` | Maximo 1000 caracteres (si se envia) | 422 | `TaskController.php:57-59` |
| `status` | Solo `'pending'` o `'completed'` | 422 | `TaskController.php:60-62` |
| `priority` | Entero entre 0 y 5 | 422 | `TaskController.php:63-65` |
| `due_date` | Formato `YYYY-MM-DD` valido (si se envia) | 422 | `TaskController.php:66-68` |

### Validaciones en TaskController (update)

Las mismas reglas se aplican campo a campo, pero solo para los campos enviados (se usa `array_key_exists` para detectar presencia). Ademas:

- Si no se envian campos, se devuelve error 422: `"No hay campos para actualizar."` (`TaskController.php:154-156`).
- Si la tarea no existe o no pertenece al usuario, se devuelve 404 (`TaskController.php:165-167`).

### Validacion de fecha

Se realiza con el metodo privado `isValidDate()` (`TaskController.php:185-189`) que usa `DateTimeImmutable::createFromFormat('Y-m-d', ...)` y comprueba que el resultado formateado coincida con la entrada (evita fechas como `2024-02-30`).

### Codigos HTTP utilizados

| Codigo | Significado | Uso |
|---|---|---|
| 200 | OK | Respuestas exitosas (login, listado, etc.) |
| 201 | Created | Registro exitoso |
| 204 | No Content | Respuesta a preflight OPTIONS |
| 400 | Bad Request | JSON invalido |
| 401 | Unauthorized | No autenticado / credenciales invalidas |
| 404 | Not Found | Ruta o recurso no encontrado |
| 409 | Conflict | Email ya registrado |
| 422 | Unprocessable Entity | Errores de validacion |

### Ejemplos de datos invalidos y respuestas esperadas

**Ejemplo 1:** Registro sin password

```json
// Request: POST /api/register
{ "name": "Ana", "email": "ana@test.com" }

// Response: 422
{ "error": "Nombre, email y contraseña son obligatorios." }
```

**Ejemplo 2:** Crear tarea con prioridad fuera de rango

```json
// Request: POST /api/tasks
{ "title": "Mi tarea", "priority": 10 }

// Response: 422
{ "error": "La prioridad debe estar entre 0 y 5." }
```

**Ejemplo 3:** Crear tarea con estado invalido

```json
// Request: POST /api/tasks
{ "title": "Mi tarea", "status": "in_progress" }

// Response: 422
{ "error": "El estado no es valido." }
```

**Ejemplo 4:** Fecha con formato incorrecto

```json
// Request: POST /api/tasks
{ "title": "Mi tarea", "due_date": "30-12-2025" }

// Response: 422
{ "error": "La fecha limite debe tener formato YYYY-MM-DD." }
```

**Ejemplo 5:** Login con credenciales incorrectas

```json
// Request: POST /api/login
{ "email": "ana@test.com", "password": "mal" }

// Response: 401
{ "error": "Credenciales inválidas." }
```

---

## Parte E — Autenticacion y control de acceso

### Gestion de sesiones

La sesion se inicia en `index.php:6` con `session_start()`. PHP genera un identificador de sesion (`PHPSESSID`) que se envia al cliente como cookie. En cada peticion posterior, PHP recupera los datos de sesion asociados a esa cookie.

### Que se guarda en `$_SESSION`

Tras un registro o login exitoso, se almacena en `$_SESSION['user']` un array con:

```php
$_SESSION['user'] = [
    'id'    => (int) $userId,
    'name'  => $name,
    'email' => $email,
];
```

- En registro: `AuthController.php:54-58`
- En login: `AuthController.php:87-91`

La contrasena **no** se almacena en la sesion.

### Como se bloquea el acceso a endpoints protegidos

La funcion `require_auth()` en `Support.php:79-87` verifica que `$_SESSION['user']` exista y no este vacia:

```php
function require_auth(): array {
    if (empty($_SESSION['user'])) {
        json_error('No autenticado.', 401);
    }
    return $_SESSION['user'];
}
```

Se invoca de dos formas:
1. **En el router** (`index.php:68`): para todas las rutas de `/api/tasks`, se llama a `require_auth()` antes de ejecutar cualquier metodo del `TaskController`.
2. **Dentro del controlador** (`AuthController.php:107`): el endpoint `/api/me` llama a `require_auth()` dentro del propio metodo `me()`.

Si el usuario no esta autenticado, se devuelve HTTP 401 con `{"error": "No autenticado."}` y se termina la ejecucion.

### Como se evita que un usuario acceda a recursos de otro

El control de acceso (autorizacion) se implementa a nivel de consultas SQL. Todas las consultas del `TaskController` incluyen la clausula `WHERE user_id = :user_id`:

| Operacion | Consulta SQL | Fichero:linea |
|---|---|---|
| Listar | `SELECT ... WHERE user_id = :user_id` | `TaskController.php:17-19` |
| Ver detalle | `SELECT ... WHERE id = :id AND user_id = :user_id` | `TaskController.php:28-30` |
| Actualizar | `UPDATE ... WHERE id = :id AND user_id = :user_id` | `TaskController.php:161` |
| Eliminar | `DELETE ... WHERE id = :id AND user_id = :user_id` | `TaskController.php:175` |

El `$userId` se obtiene de `$_SESSION['user']['id']` (a traves de `require_auth()`), no del input del cliente, lo que impide que un usuario manipule el ID para acceder a tareas ajenas.

Si un usuario intenta acceder a una tarea que no le pertenece, la consulta no devuelve filas y se responde con 404 (`"Tarea no encontrada."`), sin revelar si la tarea existe para otro usuario.

---

## Parte F — CORS, respuestas y errores

### Gestion de cabeceras CORS

Se implementa en la funcion `apply_cors()` en `Support.php:5-43`, que se ejecuta al inicio de cada peticion (`index.php:15`).

**Configuracion mediante variables de entorno:**

| Variable | Valor por defecto | Funcion |
|---|---|---|
| `CORS_ENABLED` | (activo si no es `'false'`) | Activar/desactivar CORS |
| `ALLOWED_ORIGINS` | `''` | Origenes permitidos (separados por coma) |
| `ALLOWED_METHODS` | `GET,POST,PUT,PATCH,DELETE,OPTIONS` | Metodos permitidos |
| `ALLOWED_HEADERS` | `Content-Type` | Cabeceras permitidas |
| `ALLOW_CREDENTIALS` | `'true'` | Permitir envio de cookies |

**Logica de origen:**

1. Se parsean los origenes permitidos y se compara con `$_SERVER['HTTP_ORIGIN']`.
2. Si el origen esta en la lista (o se permite `*`), se envia `Access-Control-Allow-Origin` con el origen concreto y `Vary: Origin` (`Support.php:24-26`).
3. Si se usa `*` pero sin credenciales, se envia `Access-Control-Allow-Origin: *` (`Support.php:27-29`).
4. Cuando `ALLOW_CREDENTIALS` es `true`, no se usa `*` como origen (cumpliendo la especificacion CORS).

### Respuesta a preflight OPTIONS

En `Support.php:39-42`: si el metodo es `OPTIONS`, se responde con codigo 204 (No Content) y se termina la ejecucion con `exit`. Las cabeceras CORS ya se han enviado antes, por lo que el navegador recibe los permisos necesarios sin procesar la logica de la API.

### Formato uniforme de respuestas JSON

Todas las respuestas usan `json_response()` (`Support.php:45-54`):

```php
function json_response(array $payload, int $status = 200): void {
    http_response_code($status);
    header('Content-Type: application/json; charset=utf-8');
    echo json_encode($payload, JSON_UNESCAPED_UNICODE);
    exit;
}
```

- Siempre se establece `Content-Type: application/json`.
- Se usa `JSON_UNESCAPED_UNICODE` para mantener caracteres especiales sin escapar.
- Se llama a `exit` para garantizar que no se envia contenido adicional.

### Estructura de errores

Los errores se envian con `json_error()` (`Support.php:56-60`):

```php
function json_error(string $message, int $status = 400, array $extra = []): void {
    json_response(array_merge(['error' => $message], $extra), $status);
}
```

Formato de error:

```json
{ "error": "Mensaje descriptivo del error." }
```

El parametro `$extra` permite agregar campos adicionales, aunque en el codigo actual no se usa.

---

## Parte G — Propuesta de mejoras

### Mejora 1: Sustituir sesiones PHP por tokens JWT

**Problema actual:** La autenticacion se basa en sesiones PHP con cookies (`PHPSESSID`). Esto tiene varias limitaciones:

- Las sesiones son **stateful**: requieren almacenamiento en el servidor. Si se escala la aplicacion a multiples servidores, las sesiones no se comparten por defecto.
- Las cookies de sesion presentan riesgos de **CSRF** (Cross-Site Request Forgery) si no se protegen adecuadamente.
- Un cliente como una app movil o un servicio externo tiene dificultades para trabajar con cookies de sesion.

**Propuesta:** Implementar autenticacion basada en **JSON Web Tokens (JWT)**. Tras el login, el servidor genera un token firmado que contiene el `id`, `name` y `email` del usuario. El cliente lo envia en la cabecera `Authorization: Bearer <token>` en cada peticion. La funcion `require_auth()` verificaria el token en lugar de consultar `$_SESSION`.

**Beneficios:**

- **Stateless:** no requiere almacenamiento de sesion en el servidor.
- **Escalabilidad:** funciona igual con multiples servidores sin configuracion adicional.
- **Compatibilidad:** facilita el consumo de la API desde clientes diversos (SPAs, apps moviles, otros servicios).

### Mejora 2: Separar la logica de negocio en una capa de servicios

**Problema actual:** Los controladores (`AuthController`, `TaskController`) mezclan tres responsabilidades: validacion de datos, logica de negocio y acceso a base de datos. Esto dificulta las pruebas unitarias y la reutilizacion de logica.

**Propuesta:** Crear clases de servicio (`AuthService`, `TaskService`) que encapsulen la logica de negocio y el acceso a datos. Los controladores solo se encargarian de:

1. Recibir y validar la entrada.
2. Llamar al servicio correspondiente.
3. Devolver la respuesta JSON.

Ejemplo de estructura:

```
app/src/
    Controllers/
        AuthController.php    ← validacion + respuesta HTTP
        TaskController.php
    Services/
        AuthService.php       ← logica de negocio + consultas BD
        TaskService.php
```

**Beneficios:**

- **Testabilidad:** los servicios se pueden probar de forma aislada, sin simular peticiones HTTP.
- **Reutilizacion:** la misma logica podria invocarse desde otros contextos (CLI, colas, etc.).
- **Separacion de responsabilidades:** cada capa tiene un unico proposito, siguiendo el principio SRP (Single Responsibility Principle).
- **Mantenibilidad:** los cambios en la logica de negocio no afectan a la capa de presentacion y viceversa.
