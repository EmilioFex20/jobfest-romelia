# JobFest 2026

Plataforma web de JobFest Mexicali para que los estudiantes se registren y generen su CV.

## Funciones

- Registro, confirmación e inicio de sesión
- Generación y descarga de CV
- Panel de administración de usuarios

## Tecnologías

Next.js 15, TypeScript, Tailwind CSS y AWS Cognito.

## Configuración

Crea `web/.env.local` con estas variables:

- `API_BASE_URL`: URL del backend
- `COGNITO_REGION`: región de AWS
- `COGNITO_USER_POOL_ID`: grupo de usuarios
- `COGNITO_CLIENT_ID` y `COGNITO_CLIENT_SECRET`: credenciales del cliente

El backend no está en este repositorio.

## Uso

Requiere Node.js 20 o superior.

```bash
cd web
npm install
npm run dev
```

Abre http://localhost:3000. Para producción: `npm run build` y `npm start`.
