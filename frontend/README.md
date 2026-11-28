# Frontend — Proyecto-UDAW

Aplicación de página única en React 19 + Vite 8 para el gestor de rutinas de entrenamiento **Proyecto-UDAW**.

Consulta el [README principal](../README.md) para la documentación completa del proyecto, funcionalidades e instrucciones de instalación.

## Scripts

| Comando | Descripción |
| --- | --- |
| `npm ci` | Instala las dependencias a partir del lockfile |
| `npm run dev` | Arranca el servidor de desarrollo en http://localhost:5173 (redirige `/api` a http://localhost:5053) |
| `npm run build` | Compilación de producción en `dist/` |
| `npm run preview` | Previsualiza la compilación de producción |
| `npm run lint` | Ejecuta ESLint |

## Estructura

```
src/
├── api/          # Instancia de Axios + un módulo por recurso de la API
├── components/   # Layout, sidebar y modal de perfil
├── context/      # Contexto de autenticación (JWT en localStorage)
├── pages/        # Login, Register, Planning, Routines, Exercises
└── styles/       # Sistema de diseño CSS
```

## Docker

La imagen de producción se construye con `Dockerfile` y la sirve Nginx (`nginx.conf`), que redirige `/api` al servicio del backend. Se orquesta desde el `docker-compose.yml` de la raíz.
