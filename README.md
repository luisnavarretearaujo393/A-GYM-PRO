# APEX v7 — Adaptive Fitness Tracker

> Sistema adaptativo de entrenamiento y nutrición · PWA offline-first

![APEX](./icons/icon-192.png)

## ¿Qué es APEX?

APEX es una Progressive Web App (PWA) diseñada para gestionar entrenamiento de gimnasio y nutrición de forma adaptativa. Corre 100% en el navegador, sin backend ni cuenta: todos los datos se guardan en `localStorage`.

---

## Funcionalidades principales

- **Hoy / Decisión** — Evaluación diaria de fatiga y dolor lumbar para determinar el modo del día (FULL / LIGHT / SAFE)
- **Gym / Routine** — Split Push · Quad · Pull · Glute con progresión inteligente por ejercicio (sube, mantiene o baja carga automáticamente)
- **Food / Macros** — Base de datos de 25 alimentos, tracking por comida (desayuno, almuerzo, cena, snack), donut de macros y gráfico semanal de calorías
- **Stats / Log** — Registro de peso, grasa corporal, hábitos diarios y evolución temporal
- **Deload automático** — Detección por semana (múltiplo de 4) o por fatiga acumulada
- **Rest timer** — Cuenta regresiva entre series configurable por ejercicio
- **PWA instalable** — Funciona offline, se instala en iOS y Android como app nativa

---

## Estructura del proyecto

```
.
├── index.html          ← App completa (HTML + CSS + JS inline)
├── manifest.json       ← Configuración PWA
├── service-worker.js   ← Caché offline
├── icons/
│   ├── icon-192.png    ← Icono para Android / PWA
│   └── icon-512.png    ← Icono splash / maskable
└── README.md
```

---

## Publicar en GitHub Pages

1. Sube todos los archivos a un repositorio de GitHub
2. Ve a **Settings → Pages**
3. En *Source* selecciona `main` branch, carpeta `/ (root)`
4. Guarda — en 1–2 minutos tu app estará en `https://TU_USUARIO.github.io/NOMBRE_REPO/`

---

## Instalar como app (PWA)

**iOS (Safari):**  
Compartir ⬆️ → *Añadir a pantalla de inicio*

**Android (Chrome):**  
Menú ⋮ → *Instalar app* o banner automático

---

## Stack

- Vanilla HTML + CSS + JavaScript (sin dependencias)
- `localStorage` para persistencia
- Service Worker para caché offline
- Web App Manifest para instalación PWA

---

## Personalización

Edita el bloque `const workouts = { ... }` en `index.html` para cambiar ejercicios del split.  
Edita `const FOOD_DB = [ ... ]` para añadir o modificar alimentos.  
Los ajustes de perfil (peso, % grasa, factor actividad, modo calórico) se configuran desde ⚙️ dentro de la app.

---

## Licencia

Uso personal libre. Sin garantías.
