# ✦ Colekta

> Tu colección, siempre contigo

**Colekta** es una aplicación móvil offline-first para coleccionistas. Guarda, organiza y comparte visualmente tus colecciones personales: estampillas, monedas, cartas, figuras, vinilos, libros y más.

---

## 📱 Prototipo Actual

- **Archivo principal:** `index.html`
- **Dimensiones:** 390×844px (mobile-first)
- **Tecnología:** HTML5 + CSS3 + Vanilla JavaScript
- **Sin dependencias externas**
- **Estado:** Hi-Fi Prototype v1.0

---

## 🎨 Diseño Visual

### Paleta de Colores

| Color | Hex | Uso |
|-------|-----|-----|
| Cream | `#F7F2EA` | Fondo principal |
| Ink | `#1B1F23` | Texto principal |
| Teal | `#1F4E5F` | Acentos primarios |
| Gold | `#C9A86A` | Acentos premium |
| Rose | `#E8B4B8` | Chips de rareza |
| Sage | `#A8C5A0` | Estados positivos |

### Tipografía

- **Títulos:** System serif para branding
- **UI:** System sans-serif (-apple-system, BlinkMacSystemFont, Segoe UI, Roboto)

### Componentes

- Cards con bordes redondeados (8–20px)
- Sombras suaves (shadow-sm → shadow-xl)
- Micro-interacciones con transiciones de 0.15–0.3s
- Iconos: Emojis y caracteres Unicode

---

## 📑 Estructura de Pantallas

| # | Pantalla | Descripción | Estado |
|---|----------|-------------|--------|
| 01 | **Inicio** | Dashboard con KPIs, colecciones recientes, FAB | ✅ |
| 02 | **Colección** | Grid 2-col con filtros y rareza | ✅ |
| 03 | **Detalle** | Vista completa de pieza con metadata | ✅ |
| 04 | **Marcos RRSS** | Preview Instagram con 4 estilos | ✅ |
| 05 | **Crear Marco** | Editor de marco personalizado | ✅ |
| 06 | **Perfil** | Stats del usuario y settings | ✅ |

---

## 🗺️ Roadmap de Desarrollo

### 📍 Etapa 1: Prototipo (Actual)

**Objetivo:** Validar UX/UI y flujo de navegación

- [x] Canvas HTML mobile-first (390×844)
- [x] 6 pantallas interactivas
- [x] Tab bar de navegación
- [x] Filtros interactivos en colección
- [x] Editor de marcos en vivo
- [x] Modal de nueva pieza
- [x] Toast notifications
- [x] Badge "Offline Ready"

---

### 📍 Etapa 2: Funcionalidad Offline (Q1 2026)

**Objetivo:** App funcional sin conexión

- [ ] Service Worker para caching
- [ ] IndexedDB para almacenamiento local
- [ ] CRUD completo de piezas
- [ ] Sincronización diferida
- [ ] PWA manifest
- [ ] Iconos de app
- [ ] Splash screen

---

### 📍 Etapa 3: Integración de Datos (Q2 2026)

**Objetivo:** Persistencia y backup

- [ ] Exportar a JSON/CSV
- [ ] Importar desde archivo
- [ ] Backup en cloud (opcional)
- [ ] Sincronización multi-dispositivo
- [ ] Base de datos de referencia (API externa)
- [ ] Búsqueda avanzada

---

### 📍 Etapa 4: Social & Compartir (Q3 2026)

**Objetivo:** Comunidad y viralidad

- [ ] Generación de imágenes para RRSS
- [ ] Perfil público de coleccionista
- [ ] Compartir colección completa
- [ ] Sistema de valoraciones
- [ ] Marketplace P2P (opcional)
- [ ] Grupos y colecciones compartidas

---

### 📍 Etapa 5: Monetización (Q4 2026)

**Objetivo:** Sostenibilidad del proyecto

- [ ] Colekta Pro (marcos premium)
- [ ] Valuación automática con IA
- [ ] Estadísticas avanzadas
- [ ] Notificaciones de mercado
- [ ] Integración con casas de subastas
- [ ] Certificados de autenticidad digitales

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|------------|
| Frontend | HTML5 + CSS3 + Vanilla JS |
| Storage | IndexedDB / localStorage |
| PWA | Service Worker + Manifest |
| Build | None (vanilla) |
| Hosting | Cualquier servidor estático |

---

## 📦 Estructura de Archivos

```
colekta/
├── index.html          # Prototipo principal
├── README.md           # Documentación
├── src/
│   ├── css/
│   │   └── styles.css  # (Futuro) CSS modular
│   ├── js/
│   │   ├── app.js      # Lógica principal
│   │   ├── db.js       # IndexedDB wrapper
│   │   └── sw.js       # Service Worker
│   └── assets/
│       └── icons/      # Iconos PWA
└── docs/
    └── design-system.md
```

---

## 🎯 Features por Prioridad

### 🟢 Alta (MVP)

1. CRUD de piezas
2. Colecciones organizadas
3. Filtros y búsqueda
4. Marcos RRSS básicos
5. Offline-first

### 🟡 Media (V1.5)

1. Export/Import
2. Estadísticas básicas
3. Backup local
4. Marcos premium
5. Notificaciones push

### 🔴 Baja (V2.0+)

1. Marketplace
2. Valoración con IA
3. Comunidad pública
4. Integraciones externas
5. Certificados digitales

---

## 📊 Métricas de Éxito

| Métrica | Objetivo |
|---------|----------|
| Time to first piece | < 30 segundos |
| Offline functionality | 100% sin conexión |
| Frame generation | < 3 segundos |
| App size | < 500KB |
| Lighthouse score | > 90 |

---

## 🚀 Cómo Usar el Prototipo

1. **Abrir en navegador:**
   ```bash
   open index.html
   ```

2. **Modo móvil en DevTools:**
   - Chrome: `Cmd+Shift+M` (Mac) o `Ctrl+Shift+M` (Windows)
   - Seleccionar dispositivo: iPhone 12 Pro o similar (390×844)

3. **Interactuar:**
   - Tapping en tabs para navegar
   - Tapping en filtros para activar
   - Tapping en FAB (+) para abrir modal
   - Tapping en marcos para cambiar estilo

---

## 📝 Notas de Versión

### v1.0.0 (2026-01)

- Prototipo Hi-Fi inicial
- 6 pantallas completas
- Interactividad básica
- Diseño system completo
- Sin dependencias externas

---

## 👥 Equipo

- **Diseño:** UX/UI mobile-first
- **Desarrollo:** HTML/CSS/JS vanilla
- **Estado:** Prototipo funcional

---

## 📄 Licencia

Proyecto privado. Todos los derechos reservados.

---

## 📬 Contacto

Para consultas sobre el proyecto o colaboraciones.

---

> **Colekta v1.0 · Hecho con ✦ para coleccionistas**
