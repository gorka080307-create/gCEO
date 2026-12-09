# Grupo CCM — Corporación Corbacho Martínez

Portal ejecutivo de gestión integral de un holding empresarial cotizado en el IBEX 35, diseñado con estética corporativa clara, monograma geométrico **CCM** en azul marino y dorado, analítica financiera en tiempo real y cliente de correo interno impulsado por **Google Gemini AI**.

## Características principales

- **Identidad Corporativa CCM:** Monograma vectorial en doble trazo paralelo azul marino (`#0f172a`) y dorado (`#b48a28`) integrado en la pantalla de bloqueo, barra lateral y pie de página.
- **Panel Ejecutivo y Gráficos Interactivos:**
  - Cotización bursátil IBEX 35 de `CCM.MC` con actualización dinámica.
  - Distribución por sectores mediante gráfico de anillo (donut) interactivo y comparativa de ingresos/gastos.
  - **Motor de flujo de caja en vivo:** Simulación continua de ingresos y gastos operativos con control de pausa y velocidades (`1x`, `5x`, `30x`), además de cierre contable mensual.
- **Estructura Corporativa y Familiar:**
  - **Negocios (12 divisiones):** Cada empresa incluye su **Director** y **Subdirector** con teléfono directo y correo `@grupoccm.es`, posibilidad de alta, congelación, venta o edición.
  - **Cúpula Directiva y Plantilla:** Gestión de directivos y departamentos con contrataciones y despidos sin ventanas nativas del navegador (modales integrados y notificaciones Toast).
  - **Mi Gabinete Personal:** Equipo de confianza asignado directamente a **Gorka Corbacho Martínez**.
  - **Familia Propietaria:** Organigrama familiar encabezado por **Lorenzo Martínez González** (Presidente actual) y **Gorka Corbacho Martínez** (Subpresidente actual y heredero).
- **Seguridad y Escoltas (Cuadrante 24h):**
  - Asignación por turnos de **Mañana (06:00–14:00)**, **Tarde (14:00–22:00)** y **Noche (22:00–06:00)**.
  - Control de estados (**De servicio**, **Libranza**, **Vacaciones**, **Baja médica**) con alerta automática cuando un turno queda descubierto.
- **Correo Corporativo con Google Gemini AI:**
  - Bandeja de entrada y redacción de correos dirigida a directivos, subdirectores, gabinete personal o presidencia.
  - Integración directa con la API de **Google Gemini** mediante API Key propia (almacenada localmente en el navegador) para generar respuestas contextuales en personaje.

## Acceso inicial (Demo)

- **Usuario:** `admin`
- **Contraseña:** `1234`

*(Puedes modificar las credenciales, el nombre del holding o restablecer los datos iniciales desde la pestaña **Ajustes**).*

## Despliegue en GitHub Pages

Este proyecto es 100 % autocontenido en un único archivo `index.html` sin dependencias externas ni pasos de compilación:

1. Crea un repositorio nuevo en GitHub (por ejemplo, `grupo-ccm-portal`).
2. Sube los archivos `index.html` y `README.md` a la rama `main`.
3. Ve a **Settings → Pages** en tu repositorio.
4. En **Build and deployment**, selecciona **Source: Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. En unos segundos tu portal estará activo en `https://TU-USUARIO.github.io/NOMBRE-REPOSITORIO/`.
