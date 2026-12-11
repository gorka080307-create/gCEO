# Grupo CCM · Portal ejecutivo

Simulador de gestión de un holding del IBEX 35: negocios, directores, plantilla, cuentas y transferencias, Tarjeta Black, nóminas, gabinete, familia, escoltas con turnos y correo con IA (Gemini). Solo `index.html`, sin dependencias.

- Acceso inicial: `admin` / `1234` (cámbialo en Ajustes → Acceso).
- Funciona en tiempo real: correos, trámites y movimientos van apareciendo con la hora real, también mientras estás fuera.
- Ajustes → IA Gemini: tu clave de Google AI Studio (se guarda solo en tu navegador).
- Ajustes → Sincronización: URL de tu Firebase Realtime Database para usar varios dispositivos.
- **Tiempo de juego:** cada día real equivale a un mes del grupo (un año = 12 días). Cada día se pagan nóminas y cuotas, entran ingresos y salen gastos. El calendario muestra los días reales con un símbolo del mes de juego al lado.
- **Negocios:** cada uno tiene su propia tendencia (auge, estable o problemas). Los nuevos empiezan casi de cero y pueden despegar o fracasar; los que pierden dinero mucho tiempo acaban en quiebra y hay que cerrarlos (o los liquida el juzgado).
- **Seguridad:** equipo propio y pequeño (solo gastos). Escoltas tuyos, de tu padre y de la familia, conductores, vigilantes, refuerzos y tiradores solo para eventos, con un jefe que coordina.
- Si ya tenías una partida, se migra sola. Haz antes una copia en Ajustes → Datos.

## Publicar en GitHub Pages
1. Sube `index.html` y `README.md` a un repositorio.
2. Settings → Pages → rama `main`, carpeta `/ (root)` → Save.

## Novedades (tanda 5)
Crisis económicas, huelgas y convenios, inspecciones de Hacienda, escándalos, riesgo político, OPAs hostiles de fondos rivales, seguros y asesoría, proyectos e I+D, sucursales en el extranjero, fusiones y escisiones, lujo y propiedades, cartera de acciones de competidores, evolución del patrimonio y registro de decisiones.

## Escala Inditex (partida nueva)
Ingresos de unos 44.000 M€ al año (≈330.000 empleados), beneficio de ≈495 M€ al mes y capitalización de ≈160.000 M€ (alrededor del 85 % de Inditex). La partida usa la clave `ccm_v6`; la anterior se ignora y los datos viejos de Firebase se sobrescriben.


## Avisos y app instalada
Sube también `sw.js`, `manifest.webmanifest`, `icon-192.png` e `icon-512.png`. Los avisos funcionan al añadir el juego a la pantalla de inicio (iPhone) o al Dock (Mac). La campana de la barra superior los silencia o los activa en todos tus dispositivos. Sin un servidor de avisos, el iPhone solo avisa mientras la app esté abierta o en segundo plano reciente.
