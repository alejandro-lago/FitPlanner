# Proyecto-UDAW · Gestor de Rutinas de Entrenamiento

> Trabajo de Fin de Grado (TFG) — Aplicación web full-stack para consultar una biblioteca de ejercicios, crear rutinas de entrenamiento y planificarlas a lo largo de la semana.

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Licencia](https://img.shields.io/badge/Licencia-GPLv3-blue)
![Estado](https://img.shields.io/badge/estado-completado-success)

---

## Índice

- [Sobre el proyecto](#sobre-el-proyecto)
- [Funcionalidades](#funcionalidades)
- [Stack tecnológico](#stack-tecnológico)
- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Puesta en marcha](#puesta-en-marcha)
- [Referencia de configuración](#referencia-de-configuración)
- [API](#api)
- [Modelo de datos](#modelo-de-datos)
- [Solución de problemas](#solución-de-problemas)
- [Documentación](#documentación)
- [Próximas mejoras](#próximas-mejoras)
- [Licencia](#licencia)
- [Autor](#autor)

---

## Sobre el proyecto

**Proyecto-UDAW** es una aplicación de fitness full-stack en la que los usuarios pueden registrarse, consultar un catálogo de ejercicios y organizarlos en rutinas personalizadas que después se planifican en un calendario semanal.

El backend es una API REST construida con **ASP.NET Core** y **Entity Framework Core** sobre **PostgreSQL**, protegida con autenticación **JWT** y **ASP.NET Core Identity**. El frontend es una aplicación de página única en **React** servida por **Nginx**, que además redirige las peticiones a `/api` hacia el backend.

Los datos de ejercicios provienen de la API pública [ExerciseDB](https://oss.exercisedb.dev/). Si la API no está disponible, el backend recurre de forma transparente a un conjunto de datos local incluido en el proyecto (`Data/exercises.json`), de modo que la aplicación sigue funcionando sin conexión. Los ejercicios utilizados en una rutina se guardan en la base de datos local, lo que evita llamadas externas repetidas.

---

## Funcionalidades

- 🔐 **Autenticación** — registro e inicio de sesión con ASP.NET Core Identity; contraseñas con hash y sesiones gestionadas mediante tokens JWT.
- 👤 **Perfiles de usuario** — nombre completo, fecha de nacimiento, biografía, teléfono y URL de foto de perfil editables.
- 🏋️ **Catálogo de ejercicios** — búsqueda por nombre y filtro por grupo muscular, con imágenes/GIFs, músculos implicados, material e instrucciones.
- 📋 **Creador de rutinas** — crear, editar y eliminar rutinas; añadir ejercicios con series, repeticiones, descanso y notas, y reordenarlos.
- 🗓️ **Planificador semanal** — asignar rutinas a los días de la semana, navegar semana a semana y arrastrar rutinas entre días.
- 📱 **Interfaz responsive** — SPA en React + Vite con sistema de diseño propio y rutas protegidas.
- 🐳 **Despliegue con un comando** — stack de Docker Compose con PostgreSQL, la API y el frontend servido por Nginx.

<!--
## Capturas de pantalla

| Planificador | Rutinas | Ejercicios |
| --- | --- | --- |
| ![Planificador](docs/screenshots/planning.png) | ![Rutinas](docs/screenshots/routines.png) | ![Ejercicios](docs/screenshots/exercises.png) |
-->

---

## Stack tecnológico

| Capa | Tecnologías |
| --- | --- |
| **Backend** | C# / .NET 10, ASP.NET Core Web API, Entity Framework Core 10, ASP.NET Core Identity, JWT Bearer |
| **Base de datos** | PostgreSQL 17 (proveedor Npgsql, migraciones de EF Core) |
| **Frontend** | React 19, Vite 8, React Router 7, Axios, date-fns, lucide-react |
| **Infraestructura** | Docker, Docker Compose, Nginx (hosting estático + proxy inverso) |
| **Datos externos** | [API ExerciseDB](https://oss.exercisedb.dev/) con fallback local en JSON |

---

## Arquitectura

```
                    Docker Compose
┌──────────────────────────────────────────────────────────────┐
│                                                              │
│  ┌──────────────┐   /api/*    ┌──────────────────┐           │
│  │   Navegador  │ ──────────► │  Nginx  :80      │           │
│  │   SPA React  │ ◄────────── │  estático+proxy  │           │
│  └──────────────┘             └────────┬─────────┘           │
│                                        │ HTTP                │
│                               ┌────────▼─────────┐           │
│                               │ API ASP.NET Core │           │
│                               │      :8080       │           │
│                               └────────┬─────────┘           │
│                                        │ EF Core             │
│                               ┌────────▼─────────┐           │
│                               │ PostgreSQL :5432 │           │
│                               └──────────────────┘           │
│                                                              │
└──────────────────────────────────────────────────────────────┘
                                        │ HTTPS
                               ┌────────▼─────────┐
                               │  API ExerciseDB  │
                               │ (fallback: JSON) │
                               └──────────────────┘
```

- La SPA se autentica con `/api/auth/login` y guarda el JWT; Axios lo adjunta como token `Bearer` en cada petición.
- Nginx sirve el frontend compilado y redirige `/api` al backend, por lo que el navegador solo habla con un único origen (sin problemas de CORS en producción).
- En desarrollo, el servidor de Vite redirige `/api` a `http://localhost:5053`.

---

## Estructura del proyecto

```
Proyecto-UDAW/
├── Controllers/          # Endpoints de la API (Auth, Exercise, Routine, Profile)
├── Models/               # Entidades de EF Core y DTOs
├── Data/                 # AppDbContext + dataset local de ejercicios
├── Migrations/           # Migraciones de EF Core
├── Repositories/         # Abstracciones de acceso a datos
├── Services/             # Integración con ExerciseDB, caché y fallback
├── Properties/           # Perfiles de ejecución
├── frontend/             # SPA en React
│   ├── src/
│   │   ├── api/          # Cliente Axios y módulos de la API
│   │   ├── components/   # Layout, sidebar y modal de perfil
│   │   ├── context/      # Contexto de autenticación
│   │   ├── pages/        # Login, Register, Planning, Routines, Exercises
│   │   └── styles/       # Sistema de diseño CSS
│   ├── nginx.conf        # Rutas de la SPA + proxy inverso /api
│   └── Dockerfile
├── docker-compose.yml
├── Dockerfile
├── Program.cs
└── TFG-Proyect.csproj
```

---

## Puesta en marcha

### Requisitos previos

- [.NET 10 SDK](https://dotnet.microsoft.com/download) **y el runtime/targeting pack de ASP.NET Core**
- [Node.js 22+](https://nodejs.org/)
- [PostgreSQL 17](https://www.postgresql.org/) (o Docker)
- [Docker](https://www.docker.com/) + Docker Compose (opcional, para el stack completo)
- [Herramientas de EF Core](https://learn.microsoft.com/ef/core/cli/dotnet): `dotnet tool install --global dotnet-ef --version "10.*"`

> En Arch Linux, los componentes de ASP.NET Core se instalan con `aspnet-runtime` y `aspnet-targeting-pack`.

### Opción A — Docker Compose (recomendada)

1. Crea tu archivo de entorno a partir de la plantilla y rellena los valores:

   ```bash
   cp .env.example .env
   ```

   | Variable | Descripción |
   | --- | --- |
   | `DB_PASSWORD` | Contraseña del usuario `postgres` de PostgreSQL; también se pasa a la API para construir la cadena de conexión |
   | `JWT_KEY` | Clave secreta para firmar los tokens JWT (mínimo 32 caracteres) |
   | `CORS_ORIGINS` | Orígenes del frontend permitidos, separados por comas |

2. Construye y levanta el stack:

   ```bash
   docker compose up --build
   ```

3. Abre **http://localhost**. El frontend lo sirve Nginx y redirige las llamadas `/api` al contenedor del backend.

El stack no aplica las migraciones automáticamente, así que crea el esquema una vez antes de usar la aplicación. Tienes dos opciones:

- **Ejecutar las migraciones desde el host** — expón temporalmente la base de datos (`ports: ["5432:5432"]` en el servicio `db`), exporta la misma contraseña y ejecuta:

  ```bash
  export DB_PASSWORD=<DB_PASSWORD>
  dotnet ef database update
  ```

  La cadena de conexión por defecto apunta a `localhost:5432`, que ahora llega a la base de datos de Compose.

- **Migrar al arrancar** — añade `app.Services.CreateScope().ServiceProvider.GetRequiredService<AppDbContext>().Database.Migrate();` después de `var app = builder.Build();` en `Program.cs`.

### Opción B — Desarrollo local

**1. Base de datos**

Arranca PostgreSQL y crea una base de datos llamada `tfgdb` propiedad del usuario `postgres`. En una instalación limpia de Arch:

```bash
sudo pacman -S --needed postgresql
sudo -iu postgres initdb -D /var/lib/postgres/data
sudo systemctl enable --now postgresql
sudo -iu postgres psql -c "ALTER USER postgres WITH PASSWORD 'tu_contraseña';"
sudo -iu postgres createdb tfgdb
```

**2. Backend**

La contraseña de la base de datos **no se guarda en `appsettings.json`**. Se lee al arrancar de la variable de entorno `DB_PASSWORD` y se incorpora a la cadena de conexión. Configura el resto de ajustes en `appsettings.Development.json` (o mediante variables de entorno / user secrets):

```json
{
  "ConnectionStrings": {
    "Default": "Host=localhost;Port=5432;Database=tfgdb;Username=postgres"
  },
  "Jwt": {
    "Key": "una-clave-secreta-larga-de-al-menos-32-caracteres",
    "Issuer": "TfgApi",
    "Audience": "TfgReactApp",
    "ExpireMinutes": 60
  }
}
```

Después exporta la contraseña, aplica las migraciones y arranca:

```bash
export PATH="$PATH:$HOME/.dotnet/tools"
export DB_PASSWORD=tu_contraseña

dotnet restore
dotnet ef database update
dotnet run
```

> Tanto `dotnet ef` como `dotnet run` compilan la aplicación, por lo que `DB_PASSWORD` debe estar definida en la misma terminal. Si guardas la contraseña en un archivo `.env`, cárgala antes con `set -a; source .env; set +a`.

La API escucha en **http://localhost:5053**.

**3. Frontend**

```bash
cd frontend
npm ci
npm run dev
```

El servidor de desarrollo se ejecuta en **http://localhost:5173** y redirige `/api` a `http://localhost:5053` (ver `frontend/vite.config.js`).

---

## Referencia de configuración

| Ajuste | Variable de entorno (Docker) | Descripción |
| --- | --- | --- |
| `ConnectionStrings:Default` | `ConnectionStrings__Default` | Cadena de conexión a PostgreSQL (sin la contraseña) |
| `DB_PASSWORD` | `DB_PASSWORD` | Contraseña de la base de datos, inyectada en la cadena de conexión al arrancar |
| `Jwt:Key` | `Jwt__Key` | Clave simétrica para firmar los tokens |
| `Jwt:Issuer` | `Jwt__Issuer` | Emisor esperado del token |
| `Jwt:Audience` | `Jwt__Audience` | Audiencia esperada del token |
| `Jwt:ExpireMinutes` | `Jwt__ExpireMinutes` | Duración del token en minutos (por defecto `60`) |
| `CORS_ORIGINS` | `CORS_ORIGINS` | Orígenes permitidos, separados por comas |

Identity está configurado con: longitud mínima de 6 caracteres, mayúsculas, minúsculas y dígitos obligatorios, bloqueo de 5 minutos tras 5 intentos fallidos y correos electrónicos únicos.

No hay credenciales de base de datos en el repositorio: la contraseña se proporciona en tiempo de ejecución mediante `DB_PASSWORD`, tanto en local como en Docker Compose.

---

## API

Todas las rutas tienen el prefijo `/api`. Las rutas protegidas requieren la cabecera `Authorization: Bearer <token>`.

### Autenticación

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `POST` | `/auth/register` | Crea una cuenta y devuelve un JWT junto con el perfil |
| `POST` | `/auth/login` | Autentica al usuario y devuelve un JWT |

### Ejercicios

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `GET` | `/exercise` | Ejercicios guardados en la base de datos local |
| `GET` | `/exercise/{id}` | Un ejercicio concreto de la base de datos local |
| `GET` | `/exercise/all` | Catálogo completo de ExerciseDB (o fallback local) |
| `GET` | `/exercise/search?name=&bodyParts=&page=` | Búsqueda/filtrado del catálogo con paginación |

### Rutinas 🔒

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `GET` | `/routine` | Rutinas del usuario autenticado |
| `GET` | `/routine/{id}` | Detalle de la rutina con días y ejercicios |
| `POST` | `/routine` | Crea una rutina |
| `PUT` | `/routine/{id}` | Reemplaza los días y ejercicios de una rutina |
| `DELETE` | `/routine/{id}` | Elimina una rutina |

### Perfil 🔒

| Método | Endpoint | Descripción |
| --- | --- | --- |
| `GET` | `/profile` | Perfil del usuario actual |
| `PUT` | `/profile` | Actualiza los campos del perfil |

### Ejemplo

```bash
# Registro (contraseña: 6+ caracteres, mayúscula, minúscula y dígito)
curl -X POST http://localhost:5053/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"alex@example.com","password":"Passw0rd","fullName":"Alex Lago"}'

# Usar el token devuelto
curl http://localhost:5053/api/routine \
  -H "Authorization: Bearer <token>"
```

---

## Modelo de datos

```
User (IdentityUser)
 ├── FirstName, LastName, DateOfBirth, Bio, ProfilePictureUrl, CreatedAt
 └── Routines 1..*

Routine
 ├── Name, Description, UserId, CreatedAt
 ├── RoutineDays 1..*      → DayOfWeek (1 = lunes … 7 = domingo)
 └── RoutineExercises 1..* → Exercise

Exercise
 └── ExternalApiId, Name, BodyParts, TargetMuscles, SecondaryMuscles,
     Equipments, GifUrl, Instructions
```

Cuando una rutina hace referencia a un ejercicio que aún no está guardado en local, el backend lo obtiene de ExerciseDB y lo persiste, de modo que la rutina siempre apunta a un `ExerciseId` local estable.

---

## Solución de problemas

<details>
<summary><strong>La compilación falla con <code>NETSDK1226: Prune Package data not found</code></strong></summary>

Falta el targeting pack de ASP.NET Core en tu instalación de .NET.

```bash
# Arch Linux
sudo pacman -S aspnet-runtime aspnet-targeting-pack
```

En otras distribuciones, instala el runtime y el targeting pack de ASP.NET Core 10 correspondientes a tu SDK.
</details>

<details>
<summary><strong><code>dotnet ef</code> no se reconoce como comando</strong></summary>

Instala la herramienta globalmente y asegúrate de que su carpeta está en el PATH:

```bash
dotnet tool install --global dotnet-ef --version "10.*"
export PATH="$PATH:$HOME/.dotnet/tools"
```

Añade esa línea `export` a `~/.zshrc` (o `~/.bashrc`) para que sea permanente.
</details>

<details>
<summary><strong>Vite falla con <code>Cannot find native binding</code></strong></summary>

`node_modules` se copió desde otro sistema operativo y contiene el paquete `@rolldown/binding-*` equivocado. Reinstala desde cero:

```bash
cd frontend
rm -rf node_modules
npm ci
```
</details>

<details>
<summary><strong><code>relation "AspNetUsers" does not exist</code></strong></summary>

La base de datos existe pero el esquema nunca se creó. Aplica las migraciones:

```bash
export DB_PASSWORD=tu_contraseña
dotnet ef database update
```
</details>

<details>
<summary><strong><code>Failed to connect to 127.0.0.1:5432</code></strong></summary>

PostgreSQL no está en ejecución o la contraseña es incorrecta:

```bash
pg_isready -h localhost -p 5432
sudo systemctl status postgresql
```

Comprueba que `DB_PASSWORD` coincide con la contraseña configurada para el usuario `postgres`.
</details>

---

## Documentación

El repositorio incluye la documentación académica del proyecto:

- `Documentacion.pdf` — documentación completa del proyecto
- `Guía de Estilo.pdf` — guía de estilo
- `Presentacion.pdf` — presentación del proyecto

---

## Próximas mejoras

- [ ] Registro de entrenamientos y seguimiento del progreso
- [ ] Sugerencia de ejercicios aleatorios (el endpoint ya está preparado)
- [ ] Tests automatizados para controladores y servicios
- [ ] Paginación y filtros en el listado de rutinas
- [ ] Refresh tokens y autorización basada en roles

---

## Licencia

Este proyecto está bajo la **GNU General Public License v3.0**. Consulta [LICENSE](LICENSE) para más detalles.

---

## Autor

**Alejandro Lago Pereira**
Trabajo de Fin de Grado — UDAW

- GitHub: [@alejandro-lago](https://github.com/alejandro-lago)
- Email: alejandro.lago@proton.me
