# Red Confidant

App de hábitos y tareas con estética de RPG. Cada **área** de tu vida (Salud, Mente, Trabajo, Finanzas…) sube de nivel con lo que completas, y los **puntos** que ganas se canjean por recompensas que tú defines.

- **Hoy**: hábitos que tocan hoy y tareas vencidas, de hoy y sin fecha.
- **Áreas**: nivel y XP de cada una, con sus hábitos y tareas.
- **Hábitos** con días de la semana y rachas. La racha da bonus de XP.
- **Tareas** con fecha y **subtareas** en cascada.
- **Premios**: tienda de recompensas que se pagan con puntos.
- **Stats**: mapa de calor de 16 semanas, actividad de los últimos 14 días y cumplimiento por hábito.
- 4 idiomas: español, inglés, portugués y francés.
- Datos en **MySQL** (Docker), con **API REST** y sincronización opcional con **[Tududi](https://tududi.com)**.

> Proyecto personal sin relación con ningún videojuego ni editorial. El diseño, los íconos y los textos son originales.

## Reglas del juego

| Qué | Valor |
|---|---|
| XP por defecto | hábito 15 · tarea 20 · subtarea 5 (ajustable de 5 a 100) |
| Bonus de racha | +5 % por cada día seguido después del primero, máximo +50 % |
| XP para pasar del nivel N al N+1 | 40 + 20 × N (60, 80, 100… hasta el nivel 10) |
| Puntos | +1 por cada cosa completada · +10 por cada nivel que sube un área |

Si desmarcas algo, se restan su XP y su punto. El nivel no baja.

## Arranque rápido (Docker)

Requisitos: Docker con Compose.

```bash
git clone https://github.com/ityoup/persona-5-management.git
cd persona-5-management
cp .env.example .env          # opcional: contraseñas, puerto, etc.
docker compose up -d --build
```

Abre **http://127.0.0.1:8080**.

```bash
docker compose logs -f app    # ver logs
docker compose down           # detener (los datos se conservan)
docker compose down -v        # detener y BORRAR la base de datos
```

### Acceso desde otros equipos de la red (p. ej. una Raspberry Pi)
La app solo escucha en `127.0.0.1`. Para abrirla desde el celular u otra computadora, pon en `.env`:
```
APP_BIND=0.0.0.0
```
Después corre `docker compose up -d` y entra a `http://<ip-del-servidor>:8080`.

### Actualizar
```bash
git pull
docker compose up -d --build
```
Luego recarga el navegador con Ctrl+Shift+R. Las migraciones de la base se aplican solas al arrancar.

## Configuración (`.env`)

| Variable | Defecto | Para qué |
|---|---|---|
| `APP_BIND` | `127.0.0.1` | Interfaz donde escucha la app (`0.0.0.0` = toda la red) |
| `APP_PORT` | `8080` | Puerto de la app |
| `DB_PORT_HOST` | `3307` | Puerto de MySQL en el equipo (solo `127.0.0.1`) |
| `MYSQL_PASSWORD` / `MYSQL_ROOT_PASSWORD` | `pacto` / `pacto-root` | Contraseñas de MySQL. **Cámbialas antes del primer arranque** |
| `TZ` | `America/Mexico_City` | Zona horaria para decidir qué es «hoy» |
| `API_TOKEN` | *(vacío)* | Si lo defines, `/api/v1` exige `Authorization: Bearer <token>` |

`.env` está en `.gitignore`: nunca se sube al repositorio.

## Tududi (opcional)

La sincronización con Tududi está **desactivada** por defecto y se configura desde la app: toca **⚙ → Tududi**.

1. Escribe la URL de tu Tududi (p. ej. `http://192.168.1.10:3002`) y tu **token de API**, que creas en Tududi › Perfil › API Keys.
2. Pulsa **Probar conexión**.
3. Elige **Activada** y **Guardar**.

En la misma pantalla puedes elegir:
- El área que reciben las tareas importadas cuyo proyecto no se llama como ninguna área.
- El área de los hábitos importados.
- Cada cuántos minutos se sincroniza.

La configuración se guarda en MySQL (tabla `config`). El token nunca se devuelve a la app.

Qué se sincroniza, en ambos sentidos:
- **Tareas y subtareas**: crear, completar o reabrir, renombrar, cambiar la fecha y borrar. Completar en Tududi también da XP y puntos aquí.
- **Hábitos**: crear, renombrar, borrar y los días marcados de los últimos 30 días. Los hábitos con el mismo nombre se vinculan en vez de duplicarse.
- Lo que viene de Tududi lleva la etiqueta gris «Tududi».

Notas:
- Si **desactivas** la sincronización, todo se queda en la app y simplemente deja de sincronizarse.
- Si **cambias de servidor** (otra URL), se quitan los vínculos anteriores. No se borra nada de ningún lado.
- Tududi permite 100 peticiones cada 15 minutos. La app usa caché y respeta ese límite; en Ajustes verás un aviso si lo alcanza.
- Activa la sincronización en **un solo** servidor de Red Confidant.
- También puedes dar valores iniciales con `TUDUDI_URL`, `TUDUDI_TOKEN`, `TUDUDI_AREA`, `TUDUDI_AREA_HABITOS` y `TUDUDI_SYNC_MIN` en `.env`. Solo se usan mientras no guardes nada desde la app.

## API REST

Puedes crear, completar y consultar hábitos, tareas, áreas y recompensas desde scripts, atajos del celular, n8n, etc.:

```bash
curl -H "Content-Type: application/json" \
  -d '{"titulo":"Pagar internet","area":"Finanzas","fecha":"2026-12-10"}' \
  http://127.0.0.1:8080/api/v1/tareas
```

Referencia completa en **[API.md](API.md)**.

## Estructura

```
www/index.html        App completa (HTML + CSS + JS, sin dependencias)
server/server.js      Express: estado en MySQL, configuración de Tududi, archivos estáticos
server/api-v1.js      API REST /api/v1
server/tududi.js      Sincronización con Tududi
server/juego.js       Reglas (XP, rachas, niveles) compartidas por la API
db/init.sql           Esquema de MySQL
docker-compose.yml    MySQL 8.4 + app (Node 20)
```

Cómo se guardan los datos:
- La app guarda cada cambio con `PUT /api/state` y revisa cambios del servidor cada 15 s.
- Si dos cambios chocan (la app, la API y Tududi al mismo tiempo), se fusionan sin perder ediciones.
- Sin servidor, por ejemplo abriendo `www/index.html` directamente, la app funciona igual pero guarda solo en el navegador (`localStorage`).

## Android (opcional)

El proyecto también es una app de [Capacitor](https://capacitorjs.com). En el APK los datos se guardan solo en el teléfono.

- **Con GitHub Actions**: el flujo `.github/workflows/apk.yml` compila el APK. Descárgalo en Actions › «Compilar APK» › artefacto `pacto-rojo-apk`.
- **En tu equipo** (requiere Node 20+, JDK 17 y el SDK de Android):
  ```bash
  npm install
  npx cap add android
  npx cap sync android
  cd android && ./gradlew assembleDebug
  ```
  El APK queda en `android/app/build/outputs/apk/debug/app-debug.apk`.
