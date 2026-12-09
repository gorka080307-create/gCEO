# Grupo CCM — Corporación Corbacho Martínez

Portal ejecutivo de gestión integral de un holding empresarial cotizado en el IBEX 35, diseñado con estética corporativa clara, monograma geométrico **CCM** en azul marino y dorado, analítica financiera en tiempo real, sincronización en la nube entre dispositivos y cliente de correo interno impulsado por **Google Gemini AI**.

## Características principales

- **Identidad Corporativa CCM:** Monograma vectorial en doble trazo paralelo azul marino (`#0f172a`) y dorado (`#b48a28`) integrado en la pantalla de bloqueo, barra lateral y pie de página.
- **Acceso Privado:** Pantalla de inicio limpia con autenticación mediante usuario y clave de acceso (`admin` / `1234` por defecto, personalizables desde **Ajustes**).
- **Sincronización en la Nube (Ordenador ↔ Móvil):**
  - Soporta sincronización automática en tiempo real mediante **Firebase Realtime Database** (gratuita y sin servidor).
  - Basta con pegar la URL de tu base de datos Firebase en **Ajustes → Sincronización en la Nube** una sola vez en cada dispositivo para que todos los cambios (usuario, contraseña, negocios, cuentas, escoltas, correos y trámites) se guarden y sincronicen al instante entre tu ordenador y tu móvil.
  - Además, incluye exportación e importación rápida de copia de seguridad en JSON.
- **Panel Ejecutivo y Gráficos Interactivos:**
  - Cotización bursátil IBEX 35 de `CCM.MC` con actualización dinámica.
  - Distribución por sectores mediante gráfico de anillo (donut) interactivo y ranking de negocios.
  - **Motor de flujo de caja en vivo:** Simulación continua de ingresos y gastos operativos con control de pausa y velocidades (`1x`, `5x`, `30x`), además de cierre contable mensual.
- **Estructura Corporativa y Familiar:**
  - **Negocios (12 divisiones):** Cada empresa incluye su **Director** y **Subdirector** con teléfono directo y correo `@grupoccm.es`, posibilidad de alta, pausa, venta o edición.
  - **Cúpula Directiva y Plantilla:** Gestión de directivos y departamentos con contrataciones y despidos mediante modales integrados y notificaciones Toast.
  - **Mi Gabinete Personal:** Equipo de confianza asignado directamente a **Gorka Corbacho Martínez**.
  - **Familia Propietaria:** Organigrama familiar encabezado por **Lorenzo Martínez González** (Presidente actual) y **Gorka Corbacho Martínez** (Subpresidente actual y heredero).
- **Seguridad y Escoltas (Cuadrante 24h):**
  - Asignación por turnos de **Mañana (06:00–14:00)**, **Tarde (14:00–22:00)** y **Noche (22:00–06:00)**.
  - Control de estados (**De servicio**, **Libranza**, **Vacaciones**, **Baja médica**) con alerta automática cuando un turno queda descubierto.
- **Correo Corporativo con Google Gemini AI:**
  - Bandeja de entrada y redacción de correos dirigida a directivos, subdirectores, gabinete personal o presidencia.
  - Integración directa con la API de **Google Gemini** mediante API Key propia para generar respuestas contextuales en personaje.

## Cómo activar la sincronización en la nube (gratis en 2 minutos)

1. Entra en [Firebase Console](https://console.firebase.google.com/) con tu cuenta de Google y crea un proyecto (por ejemplo, `grupo-ccm`).
2. En el menú izquierdo ve a **Compilación → Realtime Database** y pulsa **Crear base de datos** (elige ubicación en Europa y empieza en **Modo de prueba** o configura reglas de lectura/escritura).
3. Copia la URL que aparece arriba en la base de datos (tiene el formato `https://tu-proyecto-default-rtdb.europe-west1.firebasedatabase.app`).
4. Abre tu portal **Grupo CCM** (en GitHub Pages o incrustado en Google Sites), entra en **Ajustes**, pega esa URL en **URL de Firebase Realtime Database** y pulsa **Conectar y sincronizar**.
5. Haz lo mismo en tu móvil (o pega la misma URL en Ajustes) y a partir de ese momento ambos dispositivos compartirán exactamente los mismos datos en tiempo real.

## Despliegue en GitHub Pages o Google Sites

- **GitHub Pages:** Sube `index.html` y `README.md` a un repositorio y activa **Settings → Pages → Deploy from a branch (`main`)**.
- **Google Sites:** Abre tu Google Site, ve a **Insertar → Incorporar**, selecciona **Incorporar código** y pega el contenido íntegro de `index.html` (o inserta la URL de GitHub Pages en **Por URL**).
