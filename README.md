# Traino.gg

Plataforma de gestión para equipos competitivos de esports (enfocada inicialmente en juegos tácticos como Rainbow Six Siege). Centraliza la agenda de entrenamientos, pizarras tácticas, fichaje de asistencia y estadísticas de rendimiento en un solo lugar, con accesos separados por rol.

**Demo en producción:** https://trainogg-production.up.railway.app/

---

## Funcionalidades por rol

* **Player:** Fichaje de entrada y salida en un clic, consulta de agenda diaria/mensual con detalle táctico, historial de asistencias y horas jugadas, pizarras de Miro embebidas, estadísticas propias y edición de perfil.
* **Coach:** Agenda visual de 24 horas (crear y editar eventos), control de asistencia del equipo en tiempo real, acceso a tableros de Miro, estadísticas por jugador, simulador de partidas y estado operativo.
* **Admin:** Panel con métricas rápidas, gestión de usuarios (alta, edición y baja de jugadores y coaches) y administración de la **Liga Global 2026** (equipos, regiones, logos y ranking).

También cuenta con versión instalable para Android (**APK** basada en **PWA** con `manifest.json` y Service Worker).

---

## Stack tecnológico

* **Backend:** Python + Django (patrón MVT y configuración global con `SystemConfigSingleton`)
* **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript
* **Analítica y gráficos:** Pandas + Chart.js
* **Base de datos:** SQLite en desarrollo / PostgreSQL en producción (`dj_database_url`)
* **Autenticación y correo:** Login tradicional con hash de Django, Google OAuth 2.0 y recuperación de contraseña por enlaces firmados vía **API HTTPS de Brevo**
* **Integraciones y archivos:** Miro (iframes embebidos), Cloudinary (imágenes de perfil) y WhiteNoise (archivos estáticos)
* **Deploy:** Railway + Gunicorn

---

## Variables de entorno (Producción)

En Railway el proyecto utiliza variables de entorno para la configuración sensible: `DATABASE_URL`, `SECRET_KEY`, `BREVO_API_KEY`, `EMAIL_HOST_USER`, `SITE_URL` y las credenciales de Cloudinary.

---

## Próximos pasos

* Bot de Discord para recordatorios y alertas de agenda en tiempo real.
* Soporte multi-juego y multi-liga.
* Reportes automáticos en PDF de asistencia y rendimiento.
* Integración con APIs oficiales para traer estadísticas de partidas de forma automática.

---

Desarrollado por **Fernando Fernández** y **Agustín Panno**  
Trabajo final para la carrera de Analista de Sistemas — Escuela Da Vinci (2026)