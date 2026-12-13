# Rutas EIA · tracker.

Aplicación web para ver en tiempo real dónde van los buses de las rutas de la Universidad EIA (campus Las Palmas).

> **Estado:** prototipo funcional en desarrollo. Aún no se ha lanzado oficialmente.

**Probar la app:** https://rutas-eia.netlify.app/

<table>
  <tr>
    <td align="center"><img src="docs/capturas/registro-claro.png" width="220" alt="Registro rápido"><br><sub>Registro rápido</sub></td>
    <td align="center"><img src="docs/capturas/mapa-claro.png" width="220" alt="Mapa en vivo de las rutas"><br><sub>Mapa en vivo</sub></td>
    <td align="center"><img src="docs/capturas/transmisor-claro.png" width="220" alt="Pantalla del transmisor"><br><sub>Transmitir ubicación</sub></td>
  </tr>
</table>

## Cómo entrar

El registro es rápido y se hace una sola vez, sin contraseña. Cualquier persona de la comunidad EIA puede entrar con su nombre y un correo institucional (`nombre.apellido@eia.edu.co`). En esta versión el correo no se verifica.

## Funcionalidades

- **Mapa en vivo**: muestra el recorrido de las 7 rutas y la ubicación actual del bus.
- **Transmisión con PIN**: un estudiante a bordo comparte el GPS de su celular desde `transmitir.html`.
- **Cupo completo**: avisa que el bus ya no hará más paradas.
- **Horarios**: próxima salida de cada ruta según la hora de Colombia.
- **Modo claro y oscuro**, pensado para usarse desde el celular.

## Tecnología

| Pieza | Herramienta |
|---|---|
| Página | HTML, CSS y JavaScript (sin frameworks) |
| Mapa | Leaflet + CARTO / OpenStreetMap |
| Tiempo real | Supabase |
| Hosting | Netlify |
| App nativa | Capacitor (iOS y Android) |

## Correrlo en local

La página es estática, no necesita compilarse. Desde la carpeta del proyecto:

```bash
python3 -m http.server 8000
# o: npx serve .
```

Luego abre `http://localhost:8000`.

Por defecto `config.js` apunta al Supabase del prototipo. Para usar tu propio proyecto de Supabase:

1. Crea el proyecto y reemplaza `SUPABASE_URL` y `SUPABASE_KEY` (la llave *publishable*) en `config.js`.
2. En **SQL Editor** ejecuta, en este orden: `schema.sql`, `usuarios.sql`, `admin.sql`, `traccar.sql` y `pines.sql` (carpeta `supabase/`).
3. En `pines.sql` reemplaza cada `CAMBIAR` por el PIN real de la ruta y no subas ese archivo con los PIN reales.

## App nativa (beta)

Ver [docs/APP.md](docs/APP.md): Capacitor para iOS y Android, con GPS en segundo plano.

## Estructura

| Archivo | Descripción |
|---|---|
| `index.html`, `app.js`, `styles.css` | Mapa para los pasajeros |
| `transmitir.html`, `transmitir.js`, `transmitir.css` | Pantalla del transmisor |
| `registro.html`, `registro.js`, `registro.css` | Registro único sin contraseña (lista de carreras en `registro.js`) |
| `admin.html`, `admin.js`, `admin.css` | Panel de administración (requiere usuario en Supabase Auth y estar en la tabla `admins`) |
| `img/` | Logos e íconos de la marca tracker. x EIA |
| `config.js` | Conexión a Supabase (llave pública) |
| `rutas.json` | Rutas, horarios y recorridos |
| `supabase/usuarios.sql` | Tabla y función del registro de usuarios |
| `supabase/admin.sql` | Lista de administradores y permiso de lectura de usuarios |
| `supabase/traccar.sql` | Funciones para transmitir con Traccar Client (`transmitir_gps`, `marcar_cupo`) |
| `supabase/functions/traccar/` | Edge Function que recibe la ubicación de Traccar Client (desplegar sin Verify JWT) |
| `supabase/schema.sql` | Tablas, seguridad y funciones de la base de datos |
| `supabase/pines.sql` | Plantilla para definir los PIN (no subir PIN reales) |
| `kml/` | Recorridos originales exportados de Google My Maps |
| `docs/` | Capturas de pantalla y guía de la app nativa |

## Autor

Creado por [José David Martínez Valencia](https://www.linkedin.com/in/jos%C3%A9-david-mart%C3%ADnez-valencia-b4b777276/), estudiante de Ingeniería Administrativa en la EIA y fundador de Martini Studio.
