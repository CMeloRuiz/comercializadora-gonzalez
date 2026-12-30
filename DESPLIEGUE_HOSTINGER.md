# Despliegue en Hostinger

Una sola app Node.js: Express sirve la API y el sitio compilado en el mismo dominio.
La base de datos y las imagenes siguen en Supabase.

## 1. Subir los cambios a GitHub
Cambios: `backend/src/server.js`, `backend/package.json`, `frontend/src/lib/api.js` y esta guia.
Revisa que `backend/.env` no aparezca en `git status`, luego commit y push.

## 2. Probar primero en un dominio temporal
En hPanel: Add website -> Web app -> importar desde GitHub, con un dominio temporal.
No toques todavia el sitio actual del cliente.

| Campo | Valor |
| --- | --- |
| Framework | Express (u "Other"), no Vite |
| Node | 22.x (el proyecto pide 22.13 o superior) |
| Root directory | la raiz del repositorio |
| Build command | `npm run build` (la instalacion de dependencias es aparte) |
| Output directory | vacio |
| Entry file | `backend/src/server.js` |

Si la pantalla muestra otros campos o no deja estos valores, detente y revisalo.

## 3. Variables de entorno
Copialas de `backend/.env`:

    DATABASE_URL            (Session pooler de Supabase)
    JWT_SECRETO
    JWT_DURACION=8h
    ADMIN_USUARIO
    ADMIN_CLAVE_HASH        (sin las comillas simples)
    SUPABASE_URL
    SUPABASE_SERVICE_KEY
    SUPABASE_BUCKET=catalogo
    MAX_IMAGEN_MB=8
    ORIGENES_PERMITIDOS=https://TEMPORAL
    VITE_SITIO_URL=https://TEMPORAL

No definas VITE_API_URL ni PORT.

## 4. Comprobar en el temporal
- /api/salud responde ok
- /api/productos?limite=1 devuelve un producto (si no, la base no conecta)
- El sitio carga el catalogo y recargar /productos no da error
- /admin: iniciar sesion y subir una foto
- "Cotizar por WhatsApp" lleva al numero correcto

## 5. Pasar al dominio real
1. Descarga un respaldo completo del sitio actual (archivos).
2. Anota los registros DNS actuales, en especial los MX del correo.
3. Si el dominio es el principal del plan, pon otro como principal primero.
4. Elimina el sitio viejo **sin marcar "Delete email service"**.
5. Conecta el dominio real a la app nueva (guia de Hostinger "replace your main website"),
   o crea de nuevo la Web app con ese dominio.
6. Cambia ORIGENES_PERMITIDOS=https://dominio,https://www.dominio y VITE_SITIO_URL=https://dominio
7. Redespliega (VITE_ se incrusta al compilar) y repite las comprobaciones.
8. Revisa que los MX no hayan cambiado y envia un correo de prueba.

## Despues
- En GitHub, el workflow "mantener-base-activa" necesita el secreto DATABASE_URL.
- Apaga Render solo cuando Hostinger funcione.
