# PrácticaLima · Bolsa de Prácticas (front)

Proyecto del curso **Programación Web 2026-2 · Universidad de Lima**. Bolsa de prácticas pre-profesionales:
los estudiantes arman su perfil y postulan; las empresas publican convocatorias y revisan postulantes.

- **Front (este repo):** React 19 + Vite + Tailwind CSS 4 + React Router.
- **API REST:** Node.js + Express 5 + Prisma 7 + PostgreSQL — repositorio aparte (`bolsa-practicas-api`).
- Todo lo que se muestra viene de la API: no hay datos fijos en las pantallas.

## Historias de usuario

| HU | Tema | Pantallas (`src/Paginas`) |
|---|---|---|
| HU-1 | Cuenta y acceso | `CAP_1`: inicio, login, registros, recuperar y cambiar contraseña, 403, 404 |
| HU-2 | Perfil del estudiante | `CAP_2`: mi perfil, editar, habilidades, experiencia, vista pública |
| HU-3 | Empresa y convocatorias | `CAP_3`: perfil de empresa, ficha pública, mis convocatorias, nueva/editar |
| HU-4 | Catálogo | `CAP_4`: catálogo con filtros, detalle, guardadas |
| HU-5 | Postulaciones | `CAP_5`: postular, confirmación, mis postulaciones, bandeja y perfil del postulante |

Piezas comunes: `src/api` (cliente HTTP y llamadas por historia), `src/context` (sesión y catálogos),
`src/componentes` (encabezado, pie, rutas protegidas y componentes comunes).

## Correr en local

Necesita la API prendida en `http://localhost:3000/api`.

```bash
cp .env.example .env     # en Windows: copy .env.example .env
npm install
npm run dev              # http://localhost:5173
```

Cuentas de prueba (contraseña `Clave1234`): `mariana.quispe@aloe.ulima.edu.pe` (estudiante),
`matias.herrera@aloe.ulima.edu.pe` (estudiante sin datos) y `seleccion@andesperu.com.pe` (empresa).

## Despliegue (GitHub Pages)

El workflow `.github/workflows/deploy.yml` compila y publica en cada push a `main`.

1. *Settings → Pages → Source:* **GitHub Actions**.
2. *Settings → Secrets and variables → Actions → Variables:* `VITE_API_URL` = `https://TU-API.onrender.com/api`.
3. En la API (Render), `CORS_ORIGINS` debe incluir `https://USUARIO.github.io`.
