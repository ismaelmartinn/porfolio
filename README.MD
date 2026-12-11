<div align="center">

<img src="frontend/img/favicon.svg" alt="" width="88">

<h1>Ismael Martín · Portfolio</h1>

<p>Mi web personal: quién soy, qué sé hacer y los proyectos que he construido.<br>Frontend estático y una API REST propia que sirve los proyectos desde PostgreSQL.</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white" alt="Bootstrap">
  <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5">
  <img src="https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white" alt="Prisma 7">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
</p>

<p>
  <a href="https://ismartin.com"><strong>Ver la web</strong></a> ·
  <a href="#api">API</a> ·
  <a href="#desarrollo-local">Desarrollo local</a>
</p>

</div>

---

## Índice

- [Qué incluye](#qué-incluye)
- [Arquitectura](#arquitectura)
- [Stack](#stack)
- [Estructura del proyecto](#estructura-del-proyecto)
- [API](#api)
- [Seguridad](#seguridad)
- [Desarrollo local](#desarrollo-local)
- [Despliegue](#despliegue)
- [Contacto](#contacto)

## Qué incluye

- **Proyectos dinámicos.** La sección de proyectos no está escrita a mano en el HTML: se carga desde la API, con sus tecnologías, estado (en desarrollo, terminado, archivado), categoría y los destacados primero.
- **Modo oscuro** que respeta la preferencia del sistema la primera vez y recuerda tu elección.
- **Diseño responsive** con menú adaptado a móvil.
- **Formulario de contacto** funcional mediante [Web3Forms](https://web3forms.com), sin servidor de correo propio.
- **SEO básico:** `sitemap.xml`, `robots.txt` y metadatos en cada página.

## Arquitectura

```mermaid
flowchart LR
    U([Visitante]) --> F["Frontend<br/>GitHub Pages<br/>ismartin.com"]
    F -- "fetch /api/proyectos" --> A["API REST<br/>Express<br/>porfolio-api.ismartin.com"]
    A -- Prisma --> D[(PostgreSQL)]
    F -- formulario --> W[Web3Forms]
```

El frontend es estático y se publica en GitHub Pages. Al cargar la página pide los proyectos a la API, que vive en en mi VPS y lee de PostgreSQL a través de Prisma.

## Stack

| Parte                      | Tecnologías                                          |
| -------------------------- | ---------------------------------------------------- |
| **Frontend**               | HTML5, CSS3, JavaScript (vanilla), Bootstrap         |
| **Backend**                | Node.js 22, Express 5, JavaScript (ES Modules)       |
| **Base de datos**          | PostgreSQL con Prisma 7                              |
| **Validación y seguridad** | Zod, Helmet, express-rate-limit                      |
| **Infraestructura**        | GitHub Pages + GitHub Actions (frontend) · VPS (API) |
| **Servicios**              | Web3Forms (formulario de contacto)                   |

## Estructura del proyecto

```text
porfolio/
├── .github/workflows/
│   └── deploy.yml               # Publica frontend/ en GitHub Pages en cada push a main
├── frontend/
│   ├── index.html               # Inicio, sobre mí y proyectos
│   ├── contacto.html            # Formulario de contacto
│   ├── css/                     # Un archivo por sección
│   ├── js/
│   │   ├── add_proyectos.js     # Pide los proyectos a la API y los pinta
│   │   ├── darkmode.js
│   │   ├── responsiveMenu.js
│   │   └── form.js              # Envío del formulario a Web3Forms
│   ├── img/
│   ├── sitemap.xml
│   └── robots.txt
└── backend/
    ├── Dockerfile               # Build multi-stage con Node 22
    ├── prisma/
    │   ├── schema.prisma        # Proyecto, Tecnologia y ProyectoImagen
    │   └── migrations/
    └── src/
        ├── index.js             # Servidor, CORS, Helmet y rate limit
        ├── routes/              # /api/proyectos y /api/tecnologias
        ├── schemas/             # Validación con Zod
        └── middleware/          # Clave de escritura y límites de peticiones
```

## API

URL base en producción: `https://porfolio-api.ismartin.com/api`

| Método   | Ruta               | Descripción                             | Auth |
| -------- | ------------------ | --------------------------------------- | :--: |
| `GET`    | `/proyectos`       | Lista los proyectos con sus tecnologías |  —   |
| `POST`   | `/proyectos`       | Crea un proyecto                        |  🔑  |
| `PUT`    | `/proyectos/:id`   | Actualiza un proyecto                   |  🔑  |
| `DELETE` | `/proyectos/:id`   | Borra un proyecto                       |  🔑  |
| `GET`    | `/tecnologias`     | Lista las tecnologías                   |  —   |
| `POST`   | `/tecnologias`     | Crea una tecnología                     |  🔑  |
| `PUT`    | `/tecnologias/:id` | Actualiza una tecnología                |  🔑  |
| `DELETE` | `/tecnologias/:id` | Borra una tecnología                    |  🔑  |

🔑 Las rutas de escritura necesitan la cabecera `Authorization: Bearer <API_WRITE_KEY>`.

<details>
<summary><strong>Ejemplo de proyecto</strong></summary>

```json
{
  "id": 1,
  "nombre": "Recurrent",
  "descripcion": "App para gestionar suscripciones y ver cuánto gastas al mes y al año.",
  "slug": "recurrent",
  "web_url": null,
  "github": "https://github.com/ismaelmartinn/recurrent",
  "estado": "EN_DESARROLLO",
  "categoria": "PROPIO",
  "destacado": true,
  "tecnologias": [
    { "id": 1, "nombre": "React", "slug": "react" },
    { "id": 2, "nombre": "TypeScript", "slug": "typescript" }
  ]
}
```

</details>

## Seguridad

- **Rutas de escritura protegidas** con una clave en la cabecera `Authorization`. Sin ella, solo se puede leer.
- **Validación con Zod** de todo lo que entra antes de tocar la base de datos: campos obligatorios, URLs válidas, formato del `slug` y sin tecnologías duplicadas.
- **Límite de peticiones:** 100 cada 15 minutos en general y 10 cada 15 minutos para escritura.
- **Cabeceras de seguridad HTTP** con Helmet, y sin la cabecera `X-Powered-By`, para no anunciar que es Express.
- **Body limitado a 10 KB**, para que nadie pueda saturar la API con peticiones enormes.
- **CORS restringido** a `ismartin.com` y a los orígenes de desarrollo.

## Desarrollo local

### Requisitos

- [Node.js](https://nodejs.org) 22
- [pnpm](https://pnpm.io)
- Una base de datos PostgreSQL
- Una extensión tipo Live Server para el frontend (o cualquier servidor estático)

### Backend

```bash
cd backend
pnpm install
```

Crea un archivo `.env` en `backend/`:

```env
DATABASE_URL="postgresql://usuario:contraseña@localhost:5432/porfolio"
API_WRITE_KEY="una-clave-larga-y-aleatoria"
PORT=3001
```

> [!IMPORTANT]
> En local, el frontend busca la API en el puerto `3001`. Si no pones `PORT`, el backend arranca en el `4444` y no se conectarán.

Genera el cliente de Prisma, aplica las migraciones y arranca:

```bash
pnpm exec prisma generate --config prisma7.config.ts
pnpm exec prisma migrate dev --config prisma7.config.ts
pnpm dev
```

### Frontend

Abre `frontend/index.html` con Live Server (sale en `http://127.0.0.1:5500`). Cuando el frontend detecta que está en `localhost` o `127.0.0.1`, usa automáticamente la API local.

## Despliegue

- **Frontend:** cada push a `main` lanza el workflow de GitHub Actions, que publica la carpeta `frontend/` en la rama `gh-pages`. GitHub Pages la sirve en `ismartin.com` (dominio configurado con `CNAME`).
- **API:** se construye con el `Dockerfile` del backend y corre en un contenedor en mi VPS, detrás de `porfolio-api.ismartin.com`.

```bash
cd backend
docker build -t porfolio-api .
docker run -d --env-file .env -e PORT=4444 -p 4444:4444 porfolio-api
```

## Contacto

Soy **Ismael Martín**, estudiante de Desarrollo de Aplicaciones Web y desarrollador full stack.

[![Portfolio](https://img.shields.io/badge/Portfolio-ismartin.com-0a0a0a)](https://ismartin.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ismaelmartinn-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/ismaelmartinn)
[![GitHub](https://img.shields.io/badge/GitHub-ismaelmartinn-181717?logo=github&logoColor=white)](https://github.com/ismaelmartinn)
