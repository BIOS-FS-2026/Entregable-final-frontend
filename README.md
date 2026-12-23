# Frontend de la automotora

Aplicación React + Vite + Tailwind CSS conectada a la API Express + Prisma del proyecto.

## Configuración

Copia `.env.example` a `.env` y ajusta la URL si la API corre en otro puerto:

```
VITE_API_URL=http://localhost:3001
```

## Ejecutar

```
npm install
npm run dev
```

Vite se abre en `http://localhost:5173`, origen permitido por el CORS de la API.

## Rutas

- `/` listado real de vehículos (protegida, requiere sesión).
- `/vehiculos/:id` detalle de vehículo (protegida, requiere sesión).
- `/vehiculos/nuevo` formulario validado con React Hook Form + Zod (protegida).
- `/vehiculos/:id/editar` formulario de edición precargado con `PUT /api/vehiculos/:id` (protegida).
- `/login` y `/registro` autenticación con JWT (públicas).
- `*` página 404

Todas las rutas de vehículos redirigen a `/login` cuando no hay sesión; los enlaces de la
navegación también apuntan al login en ese caso. Tras iniciar sesión se vuelve a la ruta
que se intentó visitar originalmente.

La sesión se guarda en `localStorage` y el token se envía en `Authorization: Bearer <token>`.

## CRUD de vehículos

| Acción | Frontend | Endpoint |
| --- | --- | --- |
| Listar | `/` | `GET /api/vehiculos` |
| Detalle | `/vehiculos/:id` | `GET /api/vehiculos/:id` |
| Crear | `/vehiculos/nuevo` | `POST /api/vehiculos` |
| Editar | `/vehiculos/:id/editar` | `PUT /api/vehiculos/:id` |
| Eliminar | botón en detalle/listado con confirmación | `DELETE /api/vehiculos/:id` |

Las operaciones de crear, editar y eliminar requieren iniciar sesión; la API las protege con JWT.

## Estilos

Los estilos usan Tailwind CSS v4 con el plugin de Vite (`@tailwindcss/vite`).
Las clases utilitarias compartidas están en `src/estilos.ts` y el entrypoint CSS es `src/index.css`.
