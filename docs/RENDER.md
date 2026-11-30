# Desplegar App Finanzas en Render con Docker

Un Web Service ejecuta Express y sirve React en `/` y la API en `/api` desde el mismo dominio. El `Dockerfile` compila el frontend con Vite y usa el puerto `10000` de forma predeterminada. La aplicación almacena sus datos en PostgreSQL con Neon.

## Preparar la base de datos

Antes del primer despliegue, ejecuta la migración contra la base Neon que usará el servicio. Desde la raíz del repositorio, configura `DATABASE_URL` y `NODE_SECRET_KEY` en el archivo `.env` y ejecuta estos comandos en PowerShell.

```powershell
npm.cmd --prefix backend ci
npm.cmd --prefix backend run migrate
```

La migración crea el esquema cuando la base está vacía y agrega las tablas nuevas a una instalación existente. Si ya migraste esa base con la versión actual, puedes continuar directamente con el despliegue. Reserva `seed:demo` para una base de pruebas, ya que inserta una cuenta y movimientos de ejemplo.

## Crear el servicio en Render

Una vez que los cambios estén en Git, elige una de estas formas de crear el Web Service.

- **Blueprint.** En Render selecciona **New > Blueprint** y conecta el repositorio. Elige la rama que contiene `render.yaml`, completa `DATABASE_URL` y `NODE_SECRET_KEY` y selecciona **Deploy Blueprint**. El archivo define un Web Service en el plan gratuito. [Configurar un Blueprint en Render](https://render.com/docs/infrastructure-as-code#setup)
- **Panel de Render.** Selecciona **New > Web Service**, conecta el repositorio y elige **Docker** en **Language**. Deja **Root Directory** vacío para que Render use la raíz del repositorio. Usa `./Dockerfile` y `.` como ruta del Dockerfile y contexto de compilación. Deja **Docker Command** vacío y configura **Health Check Path** como `/api/health/`. Agrega las variables de entorno de la tabla. [Docker en Render](https://render.com/docs/docker) · [Verificaciones de salud](https://render.com/docs/health-checks)

Si ya tienes un Web Service de Node.js en Render, puedes conservarlo y cambiar su runtime a Docker en **Settings > Build > Source > Edit**, seleccionando el mismo repositorio. Aplica la configuración del panel indicada arriba. Si conservas el dominio, la base de datos y el valor de `NODE_SECRET_KEY`, las sesiones existentes seguirán vigentes. [Cambiar el runtime de un servicio](https://render.com/docs/native-runtimes#changing-a-services-runtime)

| Variable | Valor en Render |
| --- | --- |
| `DATABASE_URL` | Cadena de conexión de Neon con sus parámetros TLS. |
| `NODE_SECRET_KEY` | Secreto aleatorio para un despliegue nuevo o el secreto actual si reutilizas el servicio. |
| `TRUST_PROXY_HOPS` | `1`, para que Express reconozca las conexiones HTTPS detrás del proxy de Render. El Blueprint ya lo configura. |
| `ALLOWED_HOSTS` | Define esta variable si usas dominios personalizados. Incluye todos los hosts activos, separados por comas y sin `https://`, incluido el subdominio `onrender.com`. |

Render proporciona `PORT` y el subdominio `onrender.com`. Si el servicio ya tenía `ALLOWED_HOSTS` configurado, actualízalo con los hosts activos o elimina la variable para que la app use el subdominio de Render. Si reutilizas variables de desarrollo, revisa que `NODE_DEBUG_MODE` y `NODE_LOCAL_DEMO` estén en `false` o elimínalas para usar los valores de producción. React usa la ruta relativa `/api`. [Puertos de los Web Services](https://render.com/docs/web-services#port-binding) · [Variables de Render](https://render.com/docs/environment-variables#render_external_hostname)

## Comprobar el despliegue

Abre la URL del servicio en el navegador y verifica que cargue la aplicación. Visita también `/api/health/` en el mismo dominio y confirma que devuelve `{"status":"ok"}`.

- Si usas Resend para enviar códigos de acceso o recuperación, configura `RESEND_API_KEY` y `RESEND_FROM_EMAIL` en el Web Service. `RESEND_REPLY_TO_EMAIL` es opcional. [Configuración de recuperación](RECUPERACION.md)
- Si usas Stripe en modo de prueba, configura `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY` y `STRIPE_WEBHOOK_SECRET` en el Web Service. Si cambia el dominio, actualiza el endpoint de eventos Snapshot a `https://TU-SERVICIO.onrender.com/api/stripe/webhook/` o a su equivalente en tu dominio personalizado. Usa el secreto de firma de ese endpoint. [Configuración de Stripe](STRIPE.md)

Cuando la app y los flujos que uses funcionen en la nueva URL, podrás retirar los servicios antiguos que ya no reciban tráfico.

## Probar el contenedor en local

Con Docker iniciado, ejecuta estos comandos desde la raíz del repositorio. La prueba usa una base PGlite temporal dentro del contenedor y habilita HTTP para `localhost`.

```powershell
docker build -t app-finanzas .
docker run --rm -p 127.0.0.1:10000:10000 `
  -e NODE_DEBUG_MODE=true -e NODE_LOCAL_DEMO=true `
  -e NODE_LOCAL_DATABASE=/tmp/app-finanzas-db `
  app-finanzas sh -c 'node database.js migrate && exec node server.js --no-payment-worker'
```

Abre `http://localhost:10000/` en el navegador. Desde otra terminal, comprueba la API con `Invoke-RestMethod http://localhost:10000/api/health/`.
