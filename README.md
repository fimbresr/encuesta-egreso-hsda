# Encuesta de Egreso — Hospital San Diego de Alcalá

> PWA para la encuesta de egreso y satisfacción del HSDA. Diseño Liquid Glass con identidad institucional.

**URL:** https://fimbresr.github.io/encuesta-egreso-hsda/

---

## ¿Qué es?

Una aplicación web progresiva (PWA) que permite a los pacientes o familiares responder una encuesta de satisfacción al egresar del Hospital San Diego de Alcalá. Los datos se envían directamente a una hoja de cálculo de Google Sheets mediante Google Apps Script.

---

## Funcionalidad

### Formulario (3 secciones)

| Sección | Campos |
|---|---|
| **Datos del Usuario** | Nombre del paciente/familiar, nombre del empleado que registra, tipo de dependencia (Particular/Aseguradora/Convenio/Otro), nombre de aseguradora (condicional) |
| **Experiencia de Egreso** | Tiempo de espera (menor/mayor a 15 min), calificación de atención (Excelente a Pésima), contratiempo (Sí/No + motivo condicional) |
| **Comentarios Finales** | Medio por el que se enteró del hospital, si volvería (Sí definitivamente/Probablemente/No) |

### Análisis automático

Al enviar, el sistema genera un análisis psicológico basado en las respuestas:

- **Sentimiento** (Positivo/Neutro/Negativo) según la calificación de atención
- **Factores estresantes** (tiempos de espera, contratiempos)
- **Recomendaciones** automáticas (revisar procesos, seguimiento al cliente, etc.)

Este análisis se envía junto con los datos como una columna adicional en Google Sheets.

### Envío de datos

Los datos se envían a **Google Apps Script** mediante un formulario oculto + iframe (método robusto contra CORS). La URL del script está configurada en la variable `SCRIPT_URL` del archivo `index.html`.

**Para cambiar el endpoint:** editar la línea `const SCRIPT_URL = "..."` en `index.html`.

---

## Modo oscuro / claro

- Botón en la esquina superior derecha del header (🌙 / ☀️)
- Se guarda la preferencia en `localStorage`
- Respeta la preferencia del sistema operativo (`prefers-color-scheme`)
- Persiste entre sesiones

---

## Instalación como PWA

### En Android
1. Abrir la URL en Chrome
2. Aparecerá un banner "Instalar app" → tocar "Instalar"
3. O: menú (⋮) → "Añadir a pantalla de inicio"

### En iPhone (Safari)
1. Abrir la URL en Safari
2. Tocar el botón "Compartir" (cuadrado con flecha)
3. Seleccionar "Añadir a pantalla de inicio"

### En escritorio (Chrome/Edge)
1. Abrir la URL
2. En la barra de direcciones aparecerá un ícono de instalar
3. O: menú (⋮) → "Instalar Encuesta HSDA"

Una vez instalada, funciona como una app nativa con su propio ícono y sin la barra del navegador.

---

## Funcionamiento offline

El **Service Worker** (`sw.js`) cachea todos los archivos necesarios:

- `index.html`
- Fuentes Avenir (Light, Medium, Black)
- Logo HSDA
- Íconos PWA

Si el usuario pierde conexión, la encuesta se carga igualmente desde caché. El envío a Google Scripts requiere conexión (se ejecuta cuando se recupera la red).

---

## Diseño Liquid Glass

El diseño usa el sistema visual de la plataforma HSDA:

| Elemento | Clase CSS | Descripción |
|---|---|---|
| Header | `.glass-dark` | Vidrio oscuro con backdrop-filter blur |
| Cards del formulario | `.solid-panel` | Superficie sólida para legibilidad |
| Mensaje de éxito | `.glass` | Vidrio claro translúcido |
| Fondo | `.app-bg` | Gradiente con blobs radiales azules |

### Paleta de colores HSDA

| Variable | Color | Uso |
|---|---|---|
| `--hsda-dark` | `#33394C` | Azul oscuro (header, botones) |
| `--hsda-mid` | `#3C5775` | Azul medio (títulos, acentos) |
| `--hsda-light` | `#A5B7CF` | Azul claro (fondos sutiles) |
| `--hsda-cream` | `#F8F4EF` | Crema (fondo claro) |

### Tipografía

- **Avenir Light** (300) — textos secundarios
- **Avenir Medium** (400) — cuerpo de texto
- **Avenir Black** (700) — títulos y botones

Fuentes embebidas en la carpeta `fonts/`.

---

## Estructura de archivos

```
pwa/
├── index.html          ← App principal (HTML + CSS + JS inline)
├── manifest.json       ← Configuración PWA (nombre, íconos, colores)
├── sw.js               ← Service Worker (cache offline)
├── README.md           ← Este archivo
├── icon-192.png        ← Ícono PWA (Android)
├── icon-512.png        ← Ícono PWA (grande)
├── img/
│   └── logo-blanco.png ← Logo HSDA horizontal (header)
└── fonts/
    ├── Avenir-Light.ttf
    ├── Avenir-Medium.ttf
    └── Avenir-Black.ttf
```

---

## Tecnologías

| Componente | Tecnología |
|---|---|
| Frontend | HTML5 + CSS3 + JavaScript vanilla |
| Diseño | Liquid Glass (CSS backdrop-filter) |
| Tipografía | Avenir (HSDA institutional) |
| PWA | Web App Manifest + Service Worker |
| Hosting | GitHub Pages |
| Backend | Google Apps Script (Google Sheets) |

---

## Google Apps Script

El script recibe los datos por POST y los escribe en una hoja de cálculo. Los campos que recibe son:

| Campo | Tipo | Descripción |
|---|---|---|
| `usuario` | Texto | Nombre del paciente/familiar |
| `num_empleado` | Texto | Empleado que registra |
| `tipo_dependencia` | Texto | Particular/Aseguradora/Convenio/Otro |
| `nombre_aseguradora` | Texto | Nombre de la aseguradora (si aplica) |
| `tiempo_espera` | Texto | Menor/Mayor a 15 minutos |
| `calificacion_atencion` | Texto | Excelente a Pésima |
| `contratiempo` | Texto | Sí/No |
| `motivo_contratiempo` | Texto | Descripción del contratiempo |
| `medio_enterado` | Texto | Cómo se enteró del hospital |
| `volveria` | Texto | Sí definitivamente/Probablemente/No |
| `Analisis de encuesta` | Texto | Análisis generado automáticamente |
| `Fecha` | Texto | Fecha de envío (Hermosillo timezone) |
| `Hora` | Texto | Hora de envío (Hermosillo timezone) |

---

## Mantenimiento

### Cambiar el endpoint de Google Scripts
Editar `index.html`, línea:
```javascript
const SCRIPT_URL = "https://script.google.com/macros/s/TU_URL/exec";
```

### Actualizar el logo
Reemplazar `img/logo-blanco.png` (recomendado: PNG con fondo transparente, ~200px de alto).

### Cambiar colores
Editar las variables CSS en `:root` dentro de `index.html`.

### Redesplegar
Hacer push al repositorio `fimbresr/encuesta-egreso-hsda`. GitHub Pages se actualiza automáticamente.

---

## Repositorio

- **GitHub:** https://github.com/fimbresr/encuesta-egreso-hsda
- **Producción:** https://fimbresr.github.io/encuesta-egreso-hsda/
