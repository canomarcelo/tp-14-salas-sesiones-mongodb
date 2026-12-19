# Sistema de reservas de salas

Aplicación web y API REST para registrar y administrar reservas de salas. Utiliza Node.js, Express, EJS, MongoDB y sesiones persistidas en MongoDB.

## Requisitos

- Node.js 20 o superior y npm.
- Una instancia de MongoDB accesible desde el equipo (local o Atlas).

## Instalación y configuración

1. Instalar dependencias:

   ```bash
   npm install
   ```

2. Copiar `.env.example` a `.env`:

   **PowerShell**

   ```powershell
   Copy-Item .env.example .env
   ```

   **macOS / Linux**

   ```bash
   cp .env.example .env
   ```

3. Editar `.env` y configurar `MONGODB_URI` con la URI de conexión de MongoDB. Generar un secreto de sesión aleatorio con:

   ```bash
   node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
   ```

   Copiar el resultado en `SESSION_SECRET`. El secreto debe tener al menos 32 caracteres. No compartirlo ni subir el archivo `.env` al repositorio.

### Variables de entorno

| Variable         | Requerida | Descripción                                                                             |
| ---------------- | --------- | --------------------------------------------------------------------------------------- |
| `PORT`           | No        | Puerto HTTP. Predeterminado: `3500`; debe estar entre `1` y `65535`.                    |
| `NODE_ENV`       | No        | Entorno de ejecución. Usa `development` para desarrollo y `production` para producción. |
| `MONGODB_URI`    | Sí        | URI MongoDB (`mongodb://` o `mongodb+srv://`) con acceso a la base de datos.            |
| `SESSION_SECRET` | Sí        | Secreto aleatorio de al menos 32 caracteres para firmar las sesiones.                   |

## Inicio

Con `.env` configurado, iniciar el servidor:

```bash
npm start
```

La aplicación informa en la consola la dirección donde quedó disponible; con la configuración predeterminada es <http://localhost:3500>. Para detenerla, usar `Ctrl+C`.

## Interfaces

### Aplicación web

Se accede desde el navegador:

| Ruta                   | Uso                                                         |
| ---------------------- | ----------------------------------------------------------- |
| `/`                    | Página de inicio.                                           |
| `/reservas`            | Listado, búsqueda y paginación de reservas.                 |
| `/reservas/nueva`      | Formulario para crear una reserva; requiere iniciar sesión. |
| `/reservas/:id`        | Detalle de una reserva.                                     |
| `/reservas/:id/editar` | Edición de una reserva; requiere iniciar sesión.            |
| `/reservas/:id/estado` | Consulta y cambio de estado.                                |
| `/auth/registro`       | Formulario de registro.                                     |
| `/auth/login`          | Formulario de inicio de sesión.                             |
| `POST /auth/salir`     | Cierre de sesión.                                           |

Los formularios de alta, edición y eliminación que modifican reservas requieren sesión. La aplicación redirige al inicio de sesión cuando se intenta una operación protegida sin autenticarse.

### API REST

Las rutas de autenticación aceptan JSON y usan la misma sesión basada en cookie que la web:

| Método y ruta             | Resultado esperado                                       |
| ------------------------- | -------------------------------------------------------- |
| `POST /api/auth/registro` | Registra una cuenta y responde con JSON (`201`).         |
| `POST /api/auth/login`    | Inicia sesión y devuelve los datos públicos del usuario. |
| `GET /api/auth/sesion`    | Devuelve la sesión activa o responde `401` si no existe. |
| `POST /api/auth/salir`    | Cierra la sesión (`204`).                                |

Las rutas de reservas están bajo `/api/reservas`:

| Método y ruta                | Uso                                                                        |
| ---------------------------- | -------------------------------------------------------------------------- |
| `GET /api/reservas`          | Lista reservas; admite `estudiante`, `sala`, `orden`, `pagina` y `limite`. |
| `GET /api/reservas/consulta` | Búsqueda paginada; admite `q`, `sala`, `orden`, `pagina` y `limite`.       |
| `GET /api/reservas/:id`      | Obtiene una reserva.                                                       |
| `POST /api/reservas`         | Crea una reserva; requiere sesión.                                         |
| `PUT /api/reservas/:id`      | Reemplaza una reserva; requiere sesión.                                    |
| `PATCH /api/reservas/:id`    | Cambia `personas` o `estado`; requiere sesión.                             |
| `DELETE /api/reservas/:id`   | Elimina una reserva; requiere sesión.                                      |

Los cambios requieren la cookie de sesión obtenida al iniciar sesión. Sin sesión, las operaciones protegidas responden `401` en la API. Una reserva usa `estudiante`, `email`, `sala`, `fecha`, `turno` y `personas`; las salas disponibles son `Sala Norte`, `Sala Sur` y `Sala Multimedia`, y los turnos son `Mañana`, `Tarde` y `Noche`.

## Comprobaciones

| Interfaz / comprobación                            | Resultado esperado                                                                                         | Resultado observado                                              |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Web: navegación, listado y formularios de reservas | Las vistas cargan y las operaciones muestran el resultado correspondiente.                                 | Correcto; las pruebas realizadas finalizaron satisfactoriamente. |
| Web: registro, inicio y cierre de sesión           | Se registra la cuenta, se mantiene la sesión al ingresar y se cierra al salir.                             | Correcto; las pruebas realizadas finalizaron satisfactoriamente. |
| API de autenticación                               | Registro e inicio de sesión responden en JSON; consulta y cierre de sesión respetan el estado de sesión.   | Correcto; las pruebas realizadas finalizaron satisfactoriamente. |
| API de reservas                                    | Lectura, búsqueda, creación, actualización y eliminación cumplen sus respuestas y restricciones de sesión. | Correcto; las pruebas realizadas finalizaron satisfactoriamente. |
| Validación y persistencia MongoDB                  | Se aceptan datos válidos, se rechazan datos inválidos y las reservas se guardan en MongoDB.                | Correcto; las pruebas realizadas finalizaron satisfactoriamente. |

También se pueden ejecutar las comprobaciones disponibles desde la terminal:

```bash
npm run check
npm run validar
npm run comprobardb
```

`npm run validar` valida una reserva de ejemplo sin guardarla en MongoDB. `npm run comprobardb` comprueba la conexión configurada. `npm run check` ejecuta las comprobaciones de formato y lint para `src` y `scripts`.
