# Lazos de Vida — backend

API de una plataforma de memoriales digitales. Cada memorial tiene un código QR que va
impreso en una placa; al escanearlo se abre la página del memorial con biografía, fotos,
videos, música y comentarios de la familia.

El modelo es B2B: un administrador da de alta clientes, les crea los memoriales, genera
los QR para imprimir y carga el contenido. El público solo lee y, con un código, comenta.

## Stack

- Node.js + Express
- MongoDB con Mongoose
- JWT y bcrypt para el panel de administración; validación con Joi
- Cloudflare R2 (API compatible con S3) para fotos, videos, fondos y música
- `qrcode` para generar los códigos en el servidor

## Estructura

Cada módulo tiene las mismas capas: rutas → controlador → servicio → repositorio.
El acceso a MongoDB vive solo en los repositorios.

```
src/
├── modules/
│   ├── auth/         # login del administrador
│   ├── admin/        # estadísticas y búsqueda del panel
│   ├── clients/      # clientes (código único CL-XXX)
│   ├── profiles/     # memoriales
│   ├── qr/           # generación de QR y estadísticas de visitas
│   ├── media/        # subida y gestión de archivos en R2
│   ├── comentarios/  # comentarios con código de acceso
│   └── dashboard/    # tema y secciones de cada memorial
├── models/           # esquemas de Mongoose
├── services/storage/ # cliente de Cloudflare R2
├── middleware/
└── routes/index.js   # monta todo bajo /api
```

## Cómo correrlo

```bash
npm install
# crea un .env con las variables de abajo
npm run dev            # nodemon
npm start              # producción
```

### Variables de entorno

Los valores reales no van en el repo. Sin `JWT_SECRET` propio y largo, el panel no es seguro.

| Variable | Para qué |
|---|---|
| `PORT` | puerto del servidor |
| `MONGODB_URI` | conexión a MongoDB |
| `JWT_SECRET`, `JWT_EXPIRES_IN` | firma y duración de la sesión del administrador |
| `FRONTEND_URL` | origen permitido por CORS |
| `QR_BASE_URL` | URL pública que se codifica en cada QR (`https://…/memorial`) |
| `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, `R2_PUBLIC_URL` | almacenamiento de archivos |
| `MAX_PHOTO_SIZE_MB`, `MAX_FILE_SIZE_MB`, `MAX_AUDIO_SIZE_MB` | límites de subida (por defecto 5, 100 y 20 MB) |

`QR_BASE_URL` tiene que ser el dominio público: si queda en `localhost`, el QR abre en la
computadora pero no en un celular.

## API

Todo cuelga de `/api`. Las rutas del panel piden `Authorization: Bearer <token>`.

| Área | Rutas principales |
|---|---|
| Autenticación | `POST /auth/login`, `GET /auth/profile` |
| Panel | `GET /admin/dashboard`, `GET /admin/search?q=` |
| Clientes | `GET/POST /clients`, `GET /clients/:id`, `GET /clients/code/:code` |
| Memoriales | `POST /profiles`, `GET /profiles/:id`, `GET /profiles/client/:clientId` |
| Público (sin sesión) | `GET /profiles/:id/public`, `GET /media/public/:profileId`, `GET /dashboard/public/:profileId` |
| Comentarios (con código) | `POST /memorial/:qrCode/validar-codigo`, `GET/POST /memorial/:qrCode/comentarios`, `POST /memorial/:qrCode/comentarios/:id/responder` |

### Comentarios

Cada memorial puede tener dos códigos: uno para que los familiares comenten y otro para
el cliente, que además puede responder. Sin código no se comenta: no hace falta crear
cuentas y no entra spam.

## Estado y pendientes

En producción: el front en Vercel y esta API en Render.

Pendiente, en orden:

- Tests automáticos (hoy no hay).
- Activar `helmet` y el límite de intentos del login: las dependencias están instaladas
  pero no configuradas en `server.js`.
- Conectar `compressionService` (sharp y ffmpeg) a la subida: hoy los archivos se guardan
  tal como llegan, dentro de los límites de tamaño.
