# 🚗 CAR DETAILING MARKETPLACE — PROJECT FOUNDATION

---

## 1. NOMBRE & MARCA

### Nombre Comercial: **GLOSS**
> Subtítulo de posicionamiento: *"Find your detailer."*

**¿Por qué GLOSS?**
- Corto, memorable, pronunciable en español e inglés
- Referencia directa al mundo del detailing (gloss = brillo, acabado)
- Transmite calidad, precisión y resultado final impecable
- Dominio y handle de redes sociales altamente disponible: `@glossapp`
- Escala bien internacionalmente sin perder identidad local

**Alternativas de nombre consideradas:**
| Nombre | Concepto | Descartado por |
|--------|----------|----------------|
| DETAILO | Directo | Suena genérico |
| SHINE | Brillo | Muy común en inglés |
| LUSTER | Lustre/acabado | Difícil de pronunciar |
| GLOSS ✅ | Acabado brillante | **ELEGIDO** |

---

## 2. ARQUETIPO DE MARCA

### Arquetipo Principal: **El Creador + El Sabio**

| Dimensión | Definición |
|-----------|------------|
| **Arquetipo** | Creador (craftsmanship, precisión, orgullo del trabajo) + Sabio (confianza, expertise, selección curada) |
| **Personalidad** | Confiable, moderno, aspiracional pero accesible |
| **Voz de marca** | Directa, limpia, con carácter. Sin exagerar, sin ser fría. |
| **Promesa** | "Tu carro merece lo mejor. Nosotros te conectamos con quien lo logra." |

**Referentes de marca:**
- Estética: Uber + Airbnb (confianza + comunidad)
- Tono: Notion + Linear (minimalismo con carácter)
- Industria: DetailingWorld, AutoGeek (credibilidad técnica)

---

## 3. IDENTIDAD VISUAL

### Paleta de Colores
```
Primary:    #0A0A0F   — Negro profundo (fondo premium)
Accent:     #C8FF00   — Lima eléctrico (energía, modernidad)
Surface:    #141418   — Gris carbón (cards, componentes)
Muted:      #2A2A35   — Bordes y separadores
Text:       #F0F0F5   — Texto principal
Subtext:    #8888A0   — Texto secundario
```
> Combinación dark-first con un accent neón que rompe sin volverse agresivo. Evoca precisión técnica y premium urbano.

### Tipografía
```
Display:  "Syne" — Bold/ExtraBold (headings, hero)
Body:     "DM Sans" — Regular/Medium (UI, párrafos)
Mono:     "JetBrains Mono" — Detalles técnicos, precios
```

### Concepto de Logo — 3 Opciones

**Opción A — Wordmark Minimalista**
- Tipografía "GLOSS" en Syne ExtraBold
- La "O" reemplazada por un círculo con reflejo (representando el acabado)
- Todo en blanco/lima sobre fondo negro

**Opción B — Icono + Wordmark**
- Ícono: gota estilizada con reflejo (referencia a producto de detailing)
- Wordmark lateral en Syne
- Versátil para app icon y branding completo

**Opción C — Monograma Geométrico**
- "G" construida con líneas de precisión (estilo técnico/automotriz)
- Puede funcionar como app icon standalone
- Wordmark "GLOSS" debajo para uso extendido

> **Recomendación:** Opción B para la app, Opción A para la landing page.

---

## 4. APPROACH FUNCIONAL — SISTEMA MARKETPLACE

### Modelo de Operación: **Two-sided Marketplace**

```
LADO OFERTA          PLATAFORMA           LADO DEMANDA
Detailers        ←→   GLOSS App   ←→      Dueños de carros
Independientes         (GAM, CR)           Clase media-alta
```

### Roles de Usuario

#### 👤 Cliente (Car Owner)
- Busca detailers por ubicación, servicio, precio y rating
- Agenda citas directamente desde la app
- Paga dentro de la plataforma (o coordina pago)
- Deja reseñas y valoraciones
- Gestiona historial de servicios de su vehículo

#### 🔧 Detailer (Service Provider)
- Crea perfil profesional con portafolio de trabajos
- Define sus servicios, precios y disponibilidad
- Recibe solicitudes y confirma bookings
- Gestiona agenda y clientes
- Recibe pagos/notificaciones

### Flujos Core del Sistema

**Flujo Cliente:**
```
Onboarding → Browse/Search → Ver Perfil Detailer
→ Seleccionar Servicio → Agendar → Confirmar
→ Servicio completado → Reseña → Historial
```

**Flujo Detailer:**
```
Registro/Verificación → Setup Perfil + Servicios
→ Recibir solicitudes → Confirmar/Rechazar
→ Ejecutar servicio → Recibir pago → Analytics
```

### Features MVP (v1.0)

| Feature | Cliente | Detailer | Prioridad |
|---------|---------|----------|-----------|
| Auth (email/Google) | ✅ | ✅ | P0 |
| Perfil de usuario | ✅ | ✅ | P0 |
| Listado de detailers | ✅ | — | P0 |
| Perfil de detailer + portafolio | ✅ | ✅ | P0 |
| Catálogo de servicios | ✅ | ✅ | P0 |
| Booking/agendamiento | ✅ | ✅ | P0 |
| Notificaciones push | ✅ | ✅ | P1 |
| Reseñas y ratings | ✅ | — | P1 |
| Historial de servicios | ✅ | ✅ | P1 |
| Búsqueda por filtros | ✅ | — | P1 |
| Dashboard detailer | — | ✅ | P1 |
| Chat in-app | ✅ | ✅ | P2 |
| Pagos integrados | ✅ | ✅ | P2 |

---

## 5. ARQUITECTURA TÉCNICA

### Stack (alineado con experiencia TURIK/NUBBUS)

```
Frontend Mobile:   React Native + Expo CLI
Styling:           NativeWind (Tailwind para RN)
Backend/DB:        Supabase (PostgreSQL + Auth + Storage)
Landing Page:      Astro
State Management:  Zustand
Navigation:        Expo Router (file-based)
Notifications:     Expo Notifications
Maps:              React Native Maps + Google Maps API
```

### Estructura de Base de Datos (Supabase)

```sql
users          — perfil base (ambos roles)
detailers      — info profesional, ubicación, verificado
services       — catálogo de servicios por detailer
bookings       — solicitudes y citas
reviews        — reseñas y ratings
portfolio      — fotos de trabajos anteriores
vehicles       — carros registrados por cliente
```

---

## 6. SCREENS A DISEÑAR (Bocetos Figma)

### Flujo Cliente
1. **Splash / Onboarding** (3 slides)
2. **Login / Register**
3. **Home Feed** — detailers cerca, destacados, categorías
4. **Explore / Search** — filtros por servicio, precio, zona
5. **Detailer Profile** — bio, servicios, portafolio, reviews
6. **Service Detail** — descripción, precio, duración
7. **Booking Flow** — fecha, hora, ubicación, confirmación
8. **My Bookings** — activos e historial
9. **Review Screen**
10. **Profile / Settings**

### Flujo Detailer
11. **Detailer Dashboard** — métricas, próximas citas
12. **Manage Services** — CRUD de servicios
13. **Booking Requests** — pendientes y confirmadas
14. **Portfolio Upload**
15. **Earnings / Stats**

---

## 7. CHECKLIST DE DESARROLLADOR AMATEUR — PRE-DEV

### 🗂️ Fase 0: Fundación (Esta semana)
- [ ] Definir nombre final y reservar handle en redes (@glossapp o el elegido)
- [ ] Crear organización en GitHub: `github.com/[tu-user]/gloss-app`
- [ ] Inicializar repositorio con README estructurado
- [ ] Crear archivo `.gitignore` para Expo/React Native
- [ ] Definir estructura de branches: `main`, `dev`, `feature/*`

### ⚙️ Fase 1: Setup Técnico
- [ ] Instalar Node.js LTS + npm/yarn
- [ ] Instalar Expo CLI: `npm install -g expo-cli`
- [ ] Crear proyecto: `npx create-expo-app gloss-app`
- [ ] Configurar NativeWind en el proyecto
- [ ] Crear proyecto en Supabase (gratuito)
- [ ] Conectar Supabase al proyecto Expo
- [ ] Configurar variables de entorno (`.env`)
- [ ] Instalar Expo Go en tu celular para pruebas

### 🎨 Fase 2: Diseño (Figma)
- [ ] Crear archivo Figma con Design System base (colores, tipografías, componentes)
- [ ] Diseñar las 5 screens core del cliente primero
- [ ] Definir componentes reutilizables (Button, Card, BottomNav)
- [ ] Exportar assets (íconos, imágenes) en formato correcto para RN
- [ ] Hacer handoff propio: anotar spacings, tamaños, colores exactos

### 🗃️ Fase 3: Base de Datos
- [ ] Diseñar esquema de tablas en papel/Figma antes de crear en Supabase
- [ ] Crear tablas en Supabase con políticas RLS básicas
- [ ] Configurar Auth providers (email + Google OAuth)
- [ ] Probar conexión desde Expo con `@supabase/supabase-js`

### 📁 Fase 4: Repositorio y Documentación
- [ ] Escribir README con: qué es, stack, cómo correrlo localmente
- [ ] Crear carpeta `/docs` con este foundation document
- [ ] Configurar ESLint + Prettier para código limpio
- [ ] Primer commit: estructura base del proyecto

### 🚀 Fase 5: Antes de escribir la primera pantalla
- [ ] Tener diseño de al menos 3 screens en Figma
- [ ] Tener Supabase conectado y auth funcionando
- [ ] Tener repositorio con estructura de carpetas definida
- [ ] Haber corrido el proyecto en Expo Go sin errores

---

## 8. ESTRUCTURA DE CARPETAS RECOMENDADA

```
gloss-app/
├── app/                    # Expo Router (screens)
│   ├── (auth)/            # Login, Register
│   ├── (client)/          # Flujo cliente
│   ├── (detailer)/        # Flujo detailer
│   └── _layout.tsx
├── components/             # Componentes reutilizables
│   ├── ui/                # Buttons, Cards, Inputs
│   └── shared/            # Navbar, Headers
├── lib/                    # Supabase client, helpers
├── hooks/                  # Custom hooks
├── store/                  # Zustand stores
├── types/                  # TypeScript types
├── assets/                 # Imágenes, fuentes, íconos
└── constants/              # Colores, tamaños, rutas
```

---

*GLOSS — Car Detailing Marketplace | GAM, Costa Rica*
*Foundation Document v1.0 — Generado como base de desarrollo*
