# Grupo CCM · Portal Ejecutivo (IBEX 35 · Holding)

Aplicación web interactiva de gestión corporativa, tesorería consolidada, fiscalidad ejecutiva y simulación operativa en **tiempo real (`1x`)** para **Corporación Corbacho Martínez (Grupo CCM)**.

---

## Características principales

### 1. Motor de Tiempo Real (`1x`) y Evolución *Offline* (*Catch-up*)
- **Sin multiplicadores irreales:** El reloj avanza segundo a segundo a velocidad `1x` real (con opción de pausa).
- **Simulación mientras estás fuera:** Guarda la marca temporal exacta en `localStorage`. Si cierras la pestaña o sales de la aplicación y vuelves horas después, calcula automáticamente lo ocurrido durante tu ausencia teniendo en cuenta la **franja horaria** y si es **día laborable o fin de semana**, mostrando un resumen ejecutivo al regresar.
- **Simulador de ausencia:** Incluye botones rápidos (`+2h` y `+12h`) para comprobar al instante el comportamiento del holding tras un periodo sin conexión.

### 2. Mi Retribución y Fiscalidad Personal
- Permite configurar libremente el **sueldo bruto mensual como consejero ejecutivo**, **dividendos a cuenta** y **gastos de representación/dietas**.
- **Cálculo fiscal realista (España / Régimen Foral):**
  - Retención progresiva de **IRPF** (Modelo 111, mínimo legal de consejeros y escala hasta el 47–48%).
  - Tributación de **dividendos en base del ahorro** (Modelo 123, tramos del 19% al 27%).
  - Cotizaciones a **RETA / Seguridad Social** a cargo del trabajador y de la empresa.
- **Cierre mensual contable:** Al pulsar **Cerrar mes contable**, se descuentan de la caja consolidada del grupo tu retribución, las nóminas de los **8.293 empleados**, las retenciones de IRPF, la liquidación neta de **IVA (Modelo 303)**, el pago fraccionado del **Impuesto sobre Sociedades** y los gastos fijos estructurales.

### 3. Integración con Google Gemini API
- Bandeja de **Correo IA** con decisiones ejecutivas que tienen impacto real en la tesorería y en los movimientos contables.
- Dictamen fiscal automatizado sobre tu retribución mensual y generación de eventos operativos de mercado.
- Funciona tanto **conectando tu clave de Google Gemini API** (`gemini-2.5-flash` o `gemini-2.5-pro`) como de forma autónoma mediante su motor lógico integrado.

### 4. Cuadre Consolidado de 12 Divisiones
- Facturación anual consolidada de **1.115.000.000 €** repartida de forma coherente entre las 12 divisiones operativas del holding (*Siderúrgica Corbacho*, *Supermercados CCM*, *CCM Infraestructuras y Obras*, *CCM Inmobiliaria & Patrimonio*, *CCM Energía y Renovables*, entre otras).

---

## Instalación y despliegue en GitHub Pages

Este proyecto está construido en **HTML, CSS y JavaScript puro (Single-File)** sin dependencias externas ni paso de compilación (*build*):

1. Sube `index.html` y `README.md` a la raíz de tu repositorio en GitHub.
2. Ve a **Settings → Pages** en tu repositorio.
3. En **Build and deployment**, selecciona la rama `main` y la carpeta `/ (root)`, y pulsa **Save**.
4. En unos segundos tendrás el portal accesible desde tu URL de GitHub Pages (`https://tu-usuario.github.io/tu-repositorio/`).

---

## Configuración opcional de Gemini API

1. Abre la aplicación y entra en la pestaña **Ajustes y Motor IA**.
2. Introduce tu clave de [Google AI Studio](https://aistudio.google.com/) (`AIzaSy...`).
3. La clave se almacena exclusivamente de forma local en el navegador (`localStorage`) y nunca se envía a terceros fuera de la API oficial de Google Gemini.