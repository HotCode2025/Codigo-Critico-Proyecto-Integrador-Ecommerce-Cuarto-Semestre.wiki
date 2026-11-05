# Arquitectura y despliegue

## Stack

- **Frontend:** Next.js 15 (App Router), JavaScript y Tailwind CSS v4, con componentes cult-ui y shadcn/ui.
- **Backend:** Node.js y Express 5, API REST.
- **Base de datos:** PostgreSQL con Prisma.
- **Autenticación:** JWT y bcrypt.
- **Pagos:** SDK oficial de Mercado Pago, Checkout Pro (sandbox, es decir, pagos de prueba).
- **Emails:** Resend (comprobante de compra, recuperación de contraseña y arrepentimiento de compra).

El repositorio tiene tres carpetas: `/frontend` (Next.js), `/backend` (Express) y `/prisma` (esquema y migraciones, compartido).

## Despliegue

Cada servicio cumple una función distinta:

| Servicio | Qué hace | En este proyecto |
|---|---|---|
| NIC Argentina | Registro oficial de los dominios `.ar` | Registra `altosdeluco.com.ar` e indica que su administración está en Cloudflare |
| Cloudflare | Administra el DNS (la «agenda» que indica a qué servidor corresponde cada nombre), las redirecciones y el reenvío de correo | `www` apunta a Vercel y `altosdeluco.com.ar` redirige a `www`. Los correos a `vinoteca@altosdeluco.com.ar` se reenvían a la casilla del equipo, y los registros que verifican el dominio en Resend están cargados ahí |
| Vercel | Aloja el frontend y lo publica con HTTPS | Automático al mergear a `main` |
| Render (plan gratuito) | Ejecuta el backend | Automático al mergear a `main`. Build: `npm install && npx prisma generate && npx prisma migrate deploy`; inicio: `npm start`; carpeta raíz: `backend` |
| Neon | Base de datos PostgreSQL administrada en la nube | Base de datos de producción |
| Resend | Envío de correos transaccionales | Comprobante, recuperación de contraseña y arrepentimiento, desde `vinoteca@altosdeluco.com.ar` |
| Mercado Pago | Pasarela de pagos | Checkout Pro, en modo de prueba |

**Recorrido de una consulta:** quien escribe `www.altosdeluco.com.ar` llega por Cloudflare a Vercel; la página le pide los datos a la API en Render, y Render los consulta en Neon.

Las migraciones de la base se aplican solas en cada deploy del backend.

**Plan gratuito de Render:** el backend se duerme tras un rato sin uso y la primera petición puede tardar cerca de un minuto. Conviene despertarlo con `/api/health` antes de una demostración.

## Variables de entorno

Solo se listan los **nombres**; los valores se cargan en cada servicio y nunca se suben al repositorio.

- **Backend:** `DATABASE_URL`, `PORT`, `JWT_SECRET`, `FRONTEND_URL` (la dirección pública del sitio, `https://www.altosdeluco.com.ar`, sin barra final: el backend solo acepta pedidos desde esa dirección y la usa en los links de Mercado Pago y de los mails), `BACKEND_URL`, `ADMIN_EMAILS`, `MP_ACCESS_TOKEN`, `MP_PUBLIC_KEY`, `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `EMAIL_TIENDA` (opcional), `COSTO_ENVIO` y `ENVIO_GRATIS_DESDE`.
- **Frontend:** `NEXT_PUBLIC_API_URL`.

El README del repositorio explica cómo levantar todo en local.
