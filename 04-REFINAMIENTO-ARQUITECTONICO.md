# Refinamiento Arquitectónico — App Miraña

**Versión:** 1.0  
**Fecha:** 2 de abril de 2026  
**Proyecto:** Desarrollo de una aplicación móvil intercultural bilingüe Miraña-Español  
**Convocatoria:** MinCiencias — Convocatoria 15 de 2026

---

## 1. Contexto del proyecto

**Nombre aún por definir** es una aplicación móvil de aprendizaje gamificado tipo Duolingo, enfocada en la revitalización de la lengua **Miraña** (familia bora-witoto, río Caquetá, Amazonas colombiano) y la educación en salud intercultural. Solo el 32% de la comunidad habla activamente la lengua y menos del 2% de los niños la están aprendiendo.

### 1.1 Recursos lingüísticos disponibles

| Recurso | Detalle |
|---------|---------|
| Diccionario digital FLEx | 261 entradas léxicas con traducciones al español (Se continúa trabajando)|
| Audios nativos | 261 archivos (241 WAV + 20 MP3), 22 MB total (Se continúa trabajando)|
| Cobertura de glosas | 100% en español |
| Dominios semánticos | 49% clasificados (129/261)(Se continúa trabajando) |
| Caracteres especiales | ɨ(U+0268), ʉ(U+0289), Ʉ(U+0244), Ɨ(U+0197), '(U+0027) (A medida que se agregué más vocabulario estos pueden aumentar)|
| Formato de intercambio | LIFT 0.13 (XML estándar de lingüística) |

### 1.2 Módulos temáticos (definidos por el equipo de diseño)

| # | Módulo | Estado del contenido |
|---|--------|---------------------|
| 1 | Lengua básica | ✅ 261 palabras disponibles |
| 2 | Salud preventiva | ⬜ Vocabulario por crear |
| 3 | Nutrición y alimentación | ⬜ Vocabulario por crear |
| 4 | Salud materno-infantil | ⬜ Vocabulario por crear |
| 5 | Autocuidado | ⬜ Vocabulario por crear |
| 6 | Saberes tradicionales en salud | ⬜ Vocabulario por crear |

---

## Definiciones y aclaraciones equipo de desarrollo

## 2. Drivers de arquitectura

Los drivers de arquitectura son los factores determinantes que condicionan las decisiones técnicas del proyecto. Se clasifican en cuatro categorías:

### 2.1 Requisitos funcionales clave

| ID | Driver | Descripción | Prioridad |
|----|--------|-------------|-----------|
| RF-01 | Lecciones gamificadas | Ejercicios interactivos tipo Duolingo (selección múltiple, traducción, emparejar, completar) | Crítica |
| RF-02 | Reproducción de audio nativo | Reproducir grabaciones reales de hablantes Miraña (WAV/OGG) en cada ejercicio | Crítica |
| RF-03 | Escritura con caracteres especiales | Barra de entrada para caracteres especiales sobre el teclado en ejercicios de escritura | Crítica |
| RF-04 | Persistencia de progreso | Guardar avance del usuario (XP, rachas, lecciones completadas) localmente | Alta |
| RF-05 | Contenido pedagógico estructurado | Cursos → unidades → lecciones → ejercicios, con dificultad progresiva | Alta |
| RF-06 | Gamificación — Árbol de Conocimiento | Sistema de progresión basado en la metáfora del crecimiento: **Semilla** (0-100 XP) → **Brote** (101-300 XP) → **Tallo** (301-600 XP) → **Rama** (601-1000 XP) → **Árbol de Conocimiento** (1001+ XP). Incluye rachas diarias, logros/badges y recompensas visuales por nivel | Alta |
| RF-07 | Importación de diccionario LIFT | Ingestar datos lingüísticos desde FLEx (261+ entradas) | Media |
| RF-08 | Módulos de salud intercultural | Vocabulario y lecciones sobre salud preventiva, nutrición, materno-infantil, autocuidado | Media |

### 2.2 Atributos de calidad (requisitos no funcionales)

| ID | Atributo | Escenario | Métrica objetivo |
|----|----------|-----------|------------------|
| QA-01 | **Disponibilidad offline** | El usuario abre la app sin conexión a internet y puede realizar todas las lecciones descargadas | 100% funcionalidad offline post-descarga |
| QA-02 | **Rendimiento** | El usuario abre una lección y comienza a interactuar | Carga de lección < 2 segundos |
| QA-03 | **Tamaño reducido** | El usuario descarga la app en zona con datos móviles limitados |
| QA-04 | **Usabilidad** | Un usuario con baja alfabetización digital completa su primera lección sin ayuda | Flujo intuitivo, visual, mínimo texto instructivo |
| QA-05 | **Actualizabilidad** | Se necesita corregir un bug o agregar vocabulario nuevo en campo | Actualización OTA sin pasar por Play Store |
| QA-06 | **Compatibilidad** | La app debe funcionar en dispositivos Android de gama baja-media de la comunidad | Android 8+ (API 26), 2 GB RAM mínimo |
| QA-07 | **Mantenibilidad** | Un nuevo desarrollador se integra al equipo y modifica un módulo | Clean Architecture, separación de capas, Clean Code|
| QA-08 | **Escalabilidad de contenido** | Se agrega un nuevo módulo de salud | Modelo de datos genérico

### 2.3 Restricciones del proyecto

| ID | Restricción | Impacto en la arquitectura |
|----|------------|---------------------------|
| C-01 | **Solo Android** | No se requiere build iOS; configuración de EAS y testing exclusivamente en Android |
| C-02 | **Comunidad remota (río Caquetá, Amazonas)** | Arquitectura offline-first obligatoria; descarga única de paquete de lengua |
| C-03 | **Conectividad limitada e intermitente** | Sincronización diferida; contenido embebido en la app; OTA para updates |
| C-04 | **Dispositivos de gama baja** | APK liviano, sin motor 3D, animaciones nativas eficientes, bajo consumo de RAM |
| C-05 | **Convocatoria MinCiencias 15 de 2026** | Plazos de entrega definidos; documentación técnica requerida; entregables medibles |
| C-06 | **Lengua sin soporte en TTS (Text to spech) comerciales** | Audio debe provenir de grabaciones nativas (no sintéticas) |
| C-07 | **Caracteres Unicode no estándar** | Input de texto debe soportar ɨ (U+0268) y ʉ (U+0289) entre otros caracteres especiales; descarta frameworks con teclado simulado |
| C-08 | **Equipo con perfil web/móvil** | tecnologías bajo estos perfiles |

### 2.4 Principios arquitectónicos

| Principio | Descripción | Implicación técnica |
|-----------|-------------|---------------------|
| **Offline-first** | La app funciona sin internet como caso principal | Datos y audio almacenados localmente; sincronización oportunista |
| **Content-driven** | El valor de la app está en el contenido lingüístico, no en la tecnología | Modelo de datos flexible; fácil importación desde LIFT/FLEx |
| **Simplicidad sobre sofisticación** | Código mantenible y predecible para un equipo pequeño | Clean Architecture |
| **Distribución sin fricción** | Los usuarios no tienen internet constante | APK distribuible por transferencia directa; OTA para actualizaciones posteriores | publicación en play store como ultimo alcance
| **Culturalmente apropiada** | La app respeta y refleja la identidad Miraña | Diseño visual amazónico; audio de hablantes nativos reales; validación comunitaria |

### 2.5 Mapa de influencia: Drivers → Decisiones

```
                    DRIVERS                              DECISIONES
              ┌─────────────────┐
  QA-01 ──────┤  Offline-first  ├────── Zustand persist + AsyncStorage + FileSystem
  C-02, C-03  │                 ├────── Paquete de lengua descargable
              └─────────────────┘
              ┌─────────────────┐
  QA-03 ──────┤  APK liviano    ├────── React Native (~25 MB) vs Unity (~80 MB)
  C-04        │                 ├────── Audio WAV → OGG (compresión 60%)
              └─────────────────┘
              ┌─────────────────┐
  C-07 ───────┤  Texto nativo   ├────── React Native (teclado OS) vs Unity (simulado)
  RF-03       │                 ├────── Barra de caracteres ɨ/ʉ sobre TextInput nativo
              └─────────────────┘
              ┌─────────────────┐
  QA-05 ──────┤ Actualizabilidad├────── React Native: EAS Update (OTA) — parche en KB, sin Play Store
  C-03        │                 ├────── Unity: requiere generar nuevo APK (~80 MB) y redistribuir manualmente
              │                 ├────── Flutter: Shorebird (tercero, de pago) — no nativo
              └─────────────────┘
              ┌─────────────────┐
  C-06 ───────┤  Audio real     ├────── expo-av (no TTS)
  RF-02       │                 ├────── archivos de hablantes nativos
              └─────────────────┘
              ┌─────────────────┐
  C-08 ───────┤ Stack unificado ├────── TypeScript end-to-end (frontend + backend)
  QA-07       │                 ├────── Monorepo
              └─────────────────┘
              ┌─────────────────┐
  QA-08 ──────┤   Escalable     ├────── Modelo genérico 
  RF-08       │                 ├────── Clean Architecture por módulos
              └─────────────────┘
```

---

## 3. Análisis comparativo de tecnologías

### 3.1 Framework móvil

Se evaluaron tres alternativas para el desarrollo de la aplicación móvil:

#### React Native + Expo (SDK 54)

| Aspecto | Evaluación |
|---------|-----------|
| Input de texto nativo | ✅ Excelente — usa teclado del OS, soporta caracteres especiales (ɨ, ʉ) sin problemas |
| Tamaño de APK | ✅ ~25-30 MB (liviano para zonas sin conectividad) |
| Actualizaciones OTA | ✅ EAS Update permite parches sin pasar por Play Store |
| Offline-first | ✅ AsyncStorage, SQLite, WatermelonDB — ecosistema maduro |
| UI responsiva | ✅ Flexbox nativo, adaptación automática a diferentes pantallas |
| Accesibilidad | ✅ Hereda TalkBack del OS de forma nativa (para personas con discapacidad visual)|
| Reproducción de audio | ✅ expo-av nativo de alta calidad |
| Ecosistema de plugins | ✅ +3,000 paquetes compatibles con Expo |
| Hot Reload | ✅ Fast Refresh instantáneo en desarrollo |
| Comunidad | ✅ 120K+ estrellas en GitHub, Meta como respaldo |
| Plataforma Android | ✅ Soporte nativo completo, generación directa de APK/AAB |
| Curva de aprendizaje | ✅ JavaScript/TypeScript — perfil web estándar |

**Pros:**
- Stack unificado TypeScript frontend + backend
- OTA updates críticos para comunidad remota en el Amazonas / OTA (Over-The-Air) = actualización para los usuarios finales, después de que la app ya está instalada en sus celulares. Permite enviar correcciones o contenido nuevo directamente al teléfono del usuario sin que tenga que descargar un nuevo APK.
- APK liviano para dispositivos con almacenamiento limitado
- React Native permite poner una barra de caracteres especiales encima del teclado nativo de forma natural
- Monorepo ya construido y funcional / Borrador compartido ya hay una base de código

**Contras:**
- Animaciones complejas (3D, partículas) requieren librerías adicionales
- React Native es un poco más lento que una app escrita directamente en Kotlin/Java (nativo puro de Android) para tareas que exigen mucho procesamiento del celular
- Dependencia del ecosistema Expo para algunos features nativas

#### Flutter

| Aspecto | Evaluación |
|---------|-----------|
| Input de texto | ⚠️ Motor propio (Skia), no usa componentes nativos del OS — posibles inconsistencias con teclados indígenas |
| Tamaño de APK | ⚠️ ~30-40 MB base |
| Actualizaciones OTA | ⚠️ Shorebird (tercero, de pago) — no nativo |
| Offline | ✅ Hive, Drift, SQLite disponibles |
| Lenguaje | ⚠️ Dart — el equipo necesitaría aprender un nuevo lenguaje |
| Performance | ✅ Compilación AOT, excelente rendering |
| Cross-platform | ✅ iOS + Android + Web + Desktop (innecesario para este proyecto) |

**Pros:**
- Pixel-perfect → La app se ve exactamente igual en cualquier celular Android sin importar marca o modelo, porque Flutter dibuja cada elemento por su cuenta
- Hot Reload → Los cambios en el código se reflejan al instante en pantalla sin reiniciar la app, acelerando el desarrollo
- Widget system → Incluye una librería amplia de componentes visuales prediseñados (botones, listas, animaciones) para armar interfaces rápidamente

**Contras:**
- Dart no se reutiliza con el backend (Node.js/TypeScript)
- OTA no es nativo del framework
- Curva de aprendizaje para el equipo actual
- El rendering propio puede causar problemas con teclados nativos y caracteres especiales

#### Unity

| Aspecto | Evaluación |
|---------|-----------|
| Input de texto | ❌ Simulado — no usa teclado nativo, barra de caracteres especiales extremadamente complejo |
| Tamaño de APK | ❌ ~80-100 MB mínimo (motor gráfico 3D completo) |
| Actualizaciones OTA | ❌ No soporta — requiere nuevo APK por cada cambio |
| Offline | ⚠️ PlayerPrefs limitado, SQLite con plugins de terceros |
| Accesibilidad | ❌ Sin soporte nativo de TalkBack/VoiceOver |
| Consumo de recursos | ❌ Motor 3D/físicas activos innecesariamente = más batería, más RAM |
| Cross-platform | ✅ Múltiples plataformas (innecesario para este proyecto) |
| Animaciones | ✅ Excelente para gráficos complejos y juegos |

**Pros:**
- Superior para animaciones 3D, simulaciones, juegos complejos
- Asset Store con miles de paquetes

**Contras:**
- Overkill: motor 3D/física/shaders para una app educativa que es fundamentalmente texto + audio + selección
- APK 3-4x más pesado — inviable para comunidades con conectividad limitada
- Sin OTA — no se puede corregir bugs ni agregar cambios pequeños sin redistribuir APK
- Input de texto simulado arruina la experiencia de ejercicios de escritura
- Lenguaje de programación C# no se comparte con el backend (TypeScript)
- Play Store puede clasificarla como "juego" en vez de "educación"

### 3.2 Matriz comparativa resumen

| Criterio (peso) | React Native + Expo | Flutter | Unity |
|-----------------|:-------------------:|:-------:|:-----:|
| Input de texto / caracteres especiales (crítico) | ✅ | ⚠️ | ❌ |
| Tamaño APK (alto) | ✅ 25-30 MB | ⚠️ 30-40 MB | ❌ 80-100 MB |
| OTA Updates (alto) | ✅ Nativo | ⚠️ Tercero | ❌ No |
| Offline-first (alto) | ✅ | ✅ | ⚠️ |
| Accesibilidad (medio) | ✅ | ✅ | ❌ |
| Curva de aprendizaje (medio) | ✅ JS/TS | ⚠️ Dart | ⚠️ C# |
| Stack unificado con backend (medio) | ✅ TypeScript | ❌ | ❌ |
| Reproducción de audio (alto) | ✅ | ✅ | ✅ |
| Animaciones avanzadas (bajo) | ⚠️ | ✅ | ✅ |
| Comunidad y soporte (medio) | ✅ | ✅ | ✅ |

**Decisión: React Native + Expo es la opción óptima sugerida** para una app educativa de idiomas centrada en texto, audio y selección, con requerimientos estrictos de offline, comunidad remota, y actualizaciones frecuentes de contenido.

> **Nota sobre alcance de plataforma:** El proyecto se desarrolla **exclusivamente para Android**. La comunidad Miraña utiliza dispositivos Android de gama baja-media. No se contempla desarrollo iOS en ninguna etapa. React Native se sugiere no por su capacidad cross-platform, sino por su ecosistema (Expo, OTA updates, npm), productividad de desarrollo, y manejo superior de texto nativo sobre las demás alternativas evaluadas.

---

## 4. Arquitectura técnica sugerida

### 4.1 Stack tecnológico completo

#### Frontend Móvil

| Tecnología | Versión | Propósito |
|-----------|---------|-----------|
| React Native | 0.81.5 | Framework UI para Android |
| Expo | SDK 54 | Plataforma de desarrollo, build y distribución |
| React | 19.1.0 | Motor de componentes |
| TypeScript | 5.6+ | Tipado estático |
| expo-router | 6.0.23 | Navegación file-based (tabs + stacks) |
| Zustand | 5.x | Estado global (ligero, sin boilerplate) |
| @tanstack/react-query | 5.x | Cache de datos, sincronización servidor-cliente |
| react-native-reanimated | 4.1.1 | Animaciones fluidas a 60fps (transiciones, bounces, gestos) |
| lottie-react-native | 7.x | Reproducción de animaciones Lottie (diseñador exporta desde After Effects → JSON) |
| @shopify/react-native-skia | 1.x | Gráficos 2D avanzados (Árbol de Conocimiento, efectos de partículas) |
| expo-av | 16.x | Reproducción de audio nativo (audios Miraña) |
| @react-native-async-storage/async-storage | 2.2.0 | Persistencia local |
| @react-native-community/netinfo | 12.x | Detección de conectividad |
| expo-secure-store | 15.x | Almacenamiento seguro de tokens |

#### Backend (API)

| Tecnología | Versión | Propósito |
|-----------|---------|-----------|
| Node.js | 22 LTS | Runtime del servidor |
| Fastify | 5.x | HTTP server (2x más rápido que Express) |
| TypeScript | 5.6+ | Tipado estático (mismo lenguaje que frontend) |
| Prisma | 6.x | ORM type-safe + migraciones automáticas |
| PostgreSQL | 16 Alpine | Base de datos relacional |
| Redis | 7 Alpine | Cache, sesiones, rate limiting |
| Zod | 3.x | Validación de esquemas en runtime |
| @fastify/jwt | 9.x | Autenticación JWT |
| bcryptjs | 2.x | Hash seguro de contraseñas |

#### Infraestructura y DevOps

| Tecnología | Propósito |
|-----------|-----------|
| npm workspaces | Monorepo (apps/api + apps/mobile + packages/shared) |
| Docker Compose | PostgreSQL + Redis locales reproducibles |
| EAS Build | Compilación APK/AAB en la nube (solo Android) | Gratis 30build/mes
| EAS Update | Actualizaciones OTA sin pasar por Play Store |
| GitHub | Control de versiones |

### 4.2 Arquitectura del backend — Clean Architecture

```
apps/api/src/
├── modules/
│   ├── auth/              # Autenticación y autorización
│   │   ├── domain/        # Entidades, interfaces de repositorio
│   │   ├── application/   # Casos de uso (register, login)
│   │   ├── infrastructure/ # Implementación Prisma de repositorios
│   │   └── presentation/  # Rutas Fastify, DTOs, validación Zod
│   ├── courses/           # Cursos, unidades, lecciones, ejercicios
│   │   ├── domain/
│   │   ├── application/
│   │   ├── infrastructure/
│   │   └── presentation/
│   └── progress/          # Progreso, rachas, logros, vocabulario
│       ├── domain/
│       ├── application/
│       ├── infrastructure/
│       └── presentation/
└── shared/                # Logger, config, middleware, error handling
```

**Principios aplicados:**
- Separación de concerns por capas (domain → application → infrastructure → presentation)
- Inversión de dependencias: los casos de uso dependen de interfaces, no de implementaciones
- Cada módulo es independiente y puede evolucionar sin afectar a los demás

### 4.3 Modelo de datos (12 entidades)

```
User ──────────── UserProgress ──── Lesson
  │                                    │
  ├── UserStreak                       ├── Exercise
  ├── UserAchievement ── Achievement   │
  └── UserVocabulary                   Unit
                                       │
                                     Course ── Language
```

| Modelo | Registros estimados (MVP) |
|--------|--------------------------|
| Language | 1 (Miraña) |
| Course | 1 (Miraña Básico) |
| Unit | 5-8 unidades temáticas |
| Lesson | 20-30 lecciones |
| Exercise | 120-200 ejercicios |
| User | Variable |
| UserProgress | 1 por usuario × lección |
| UserStreak | 1 por usuario |
| UserVocabulary | vocabulario x por usuario (repaso espaciado) |

### 4.4 Arquitectura de la app móvil

```
apps/mobile/
├── app/                          # expo-router (file-based routing)
│   ├── (tabs)/                   # Tab navigator
│   │   ├── learn.tsx             # Mapa zigzag de lecciones
│   │   ├── practice.tsx          # Práctica/repaso
│   │   └── profile.tsx           # Perfil y estadísticas
│   ├── lesson/
│   │   └── [id].tsx              # Motor de lecciones
│   ├── lesson-result.tsx         # Resultado de lección
│   └── _layout.tsx               # Layout raíz
├── assets/
│   ├── animations/               # Archivos Lottie del diseñador (.json)
│   │   ├── confetti.json         # Celebración al completar lección (Ejemplo)
│   │   ├── streak-fire.json      # Llama de racha diaria(Ejemplo)
│   │   ├── arbol-semilla.json    # Nivel Semilla (Ejemplo)
│   │   ├── arbol-brote.json      # Nivel Brote (Ejemplo)
│   │   ├── arbol-tallo.json      # Nivel Tallo (Ejemplo)
│   │   ├── arbol-rama.json       # Nivel Rama (Ejemplo)
│   │   └── arbol-completo.json   # Nivel Árbol de Conocimiento (Ejemplo)
│   ├── audio/                    # Audios nativos Miraña (.ogg) 
│   └── images/                   # Iconos, ilustraciones, personajes
├── src/
│   ├── components/
│   │   ├── exercises/            # 4 tipos de ejercicio
│   │   │   ├── MultipleChoice.tsx
│   │   │   ├── TranslationInput.tsx
│   │   │   ├── FillBlank.tsx
│   │   │   └── MatchPairs.tsx
│   │   └── ui/                   # Componentes reutilizables
│   │       ├── Button.tsx
│   │       ├── ProgressBar.tsx
│   │       └── SpeakButton.tsx
│   ├── stores/                   # Zustand
│   │   ├── app.store.ts          # Estado global de la app
│   │   └── lesson.store.ts       # Estado de lección activa
│   ├── services/
│   │   ├── api.ts                # Cliente HTTP
│   │   └── audio.ts              # Servicio de reproducción de audio
│   ├── constants/
│   │   └── theme.ts              # Colores, espaciado, tipografía
│   └── types/
│       └── index.ts              # Tipos compartidos
```

### 4.5 Tipos de ejercicio implementados

| Tipo | Descripción | Interacción |
|------|-------------|-------------|
| **MultipleChoice** | Pregunta + 4 opciones | Selección táctil |
| **TranslationInput** | Traducir palabra/frase | Escritura en teclado + barra para caracteres especiales|
| **FillBlank** | Completar oración | Escritura en teclado |
| **MatchPairs** | Relacionar Miraña ↔ Español | Drag & tap |

**Pendientes para Etapa 2 :**
- **ImageToWord**: Imagen → seleccionar/escribir palabra
- **ListenAndSelect**: Escuchar audio → seleccionar la traducción correcta

**Ideas para enriquecimiento futuro:**
- **PronunciationCompare**: Grabar pronunciación del usuario → comparar con audio nativo del hablante Miraña
- **SongFillBlank**: Escuchar cánticos en Miraña → completar las palabras faltantes en la letra

### 4.6 Estrategia offline

```
┌─────────────────────────────────────┐
│           Primera vez               │
│    (requiere internet una vez)      │
│                                     │
│  1. Descargar paquete de lengua     │
│     - palabras + audios (~30 MB)    │
│     - Vocabulario + ejercicios      │
│     - Metadatos de lecciones        │
│                                     │
│  2. Almacenar localmente            │
│     - AsyncStorage (progreso)       │
│     - FileSystem (audios)           │
│     - Zustand persist (estado)      │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│         Uso diario                  │
│     (sin internet necesario)        │
│                                     │
│  • Lecciones 100% offline           │
│  • Audio nativo sin streaming       │
│  • Progreso guardado localmente     │
│  • XP, rachas, Árbol de Conocimiento│
└──────────────┬──────────────────────┘
               │ Cuando hay internet
               ▼
┌─────────────────────────────────────┐
│        Sincronización               │
│                                     │
│  • Subir progreso al servidor       │
│  • Descargar nuevo contenido (OTA)  │
│  • Actualizar tabla de ranking      │
└─────────────────────────────────────┘
```

---

## 5. Plan de entregas por etapas

### ETAPA 1 — MVP Funcional (Semanas por definir)

**Objetivo:** App instalable con primer contenido real Miraña, offline first, lista para validación comunitaria.

#### Sprint 1 (Semanas por definir): Migración Miraña + Audio nativo

| Entregable | Descripción | Estado |
|-----------|-------------|--------|
| Script de importación LIFT | Parsear 261+ entradas del diccionario FLEx a JSON/DB | ⬜ Por hacer |
| Procesamiento de audio | Convertir 241+ WAV → OGG (compresión ~60%) | ⬜ Por hacer |
| Integración expo-av | Reproducción de audios nativos reales de hablantes Miraña | ⬜ Por hacer |
| Barra de caracteres especiales | Botones para caracteres especiales sobre el teclado para ejercicios de escritura | ⬜ Por hacer |
| Ejercicios pedagógicos iniciales | Crear 30-50 ejercicios de los 4 tipos (MultipleChoice, TranslationInput, FillBlank, MatchPairs) con palabras Miraña reales (No tienen orden pedagógico riguroso — son funcionales, no curriculares) | ⬜ Por hacer |
|Logo, tipografia, estilos, paleta de colores predeterminados | Diseño inicial | ⬜ Por hacer |

**Entregable:** APK con 30-50 palabras Miraña con audio nativo, 4 tipos de ejercicio funcionales y ejercicios iniciales.

#### Sprint 2 (Semanas por definir): Offline + Persistencia + Gamificación real

| Entregable | Descripción | Estado |
|-----------|-------------|--------|
| Zustand persist | Progreso, XP, rachas guardados localmente | ⬜ Por hacer |
| Paquete de lengua descargable | Bundle de audios + datos para offline | ⬜ Por hacer |
| Detección de conectividad | NetInfo para modo online/offline | ⬜ Por hacer |
| Perfil con estadísticas reales | XP acumulado, racha, lecciones completadas | ⬜ Por hacer |
| Sistema Árbol de Conocimiento | Progresión visual: Semilla → Brote → Tallo → Rama → Árbol de Conocimiento. Cada nivel desbloquea recompensa visual y badge | ⬜ Por hacer |
| 7 recursos de diseño y 4 animaciones de trasncición | Diseño complementario | ⬜ Por hacer |

**Entregable:** App completamente funcional sin internet después de descarga inicial.

#### Sprint 3 (Semanas por definir): Contenido pedagógico + Refinamiento

| Entregable | Descripción | Estado |
|-----------|-------------|--------|
| Ordenamiento pedagógico | Organizar vocabulario lecciones progresivas (lingüista) | ⬜ Por hacer |
| 5-8 unidades temáticas | Saludos, familia, naturaleza, números, cuerpo, alimentos... | ⬜ Por hacer |
| 20-30 lecciones | 5-7 ejercicios por lección, dificultad graduada | ⬜ Por hacer |
| Frases y oraciones | 15-20 frases ejemplo del lingüista (lingüista) | ⬜ Por hacer |
| UI/UX refinada | Aplicar sistema de diseño del diseñador (colores, iconos, mascota | ⬜ Por hacer |
| Onboarding | Pantallas de bienvenida y selección de meta diaria | ⬜ Por hacer |

**Entregable Sprint 3:** MVP completo para validación comunitaria — Módulo 1 (Lengua básica).

**Dependencias externas del MVP:**

> Sin estos entregables, los sprints correspondientes quedan en espera. El equipo de desarrollo no puede avanzar en esas tareas sin el insumo del responsable.

| Responsable | Entregable necesario | Qué debe entregar concretamente | Para cuándo | Qué bloquea si no llega |
|-------------|---------------------|--------------------------------|-------------|------------------------|
| **Lingüista** | Clasificación de dominios semánticos | Revisar las 132 palabras sin clasificar y asignarles categoría (animal, alimento, familia, etc.) en FLEx | Sprint 1 | El desarrollador no puede agrupar palabras por temas para los ejercicios iniciales |
| **Lingüista** | Ordenamiento pedagógico | Seleccionar ~100 palabras del diccionario y ordenarlas de fácil a difícil, agrupadas en unidades temáticas (ej: Saludos → Familia → Naturaleza) | Sprint 2 | Sprint 3 completo: no se pueden crear las 20-30 lecciones con progresión de dificultad |
| **Lingüista** | Frases y oraciones de ejemplo | Crear 15-20 frases cortas en Miraña con traducción al español para ejercicios de completar y traducir (ej: "El agua es fría" → Miraña) | Sprint 2 | Los ejercicios FillBlank y TranslationInput solo tendrían palabras sueltas, no frases |
| **Diseñador** | Sistema de diseño en Figma u otra herramienta| Archivo con: paleta de colores definitiva, tipografía, estilos de botones, tarjetas, barras de progreso, iconos | Sprint 2 | Sprint 3: la app funciona pero con UI genérica, sin identidad visual propia |
| **Diseñador** | Mascota/personajes guías | Diseñar personajes que acompañen al usuario (animal amazónico, niño Miraña, etc.) con expresiones básicas (feliz, triste, motivando) | Sprint 3 | Sprint 4: no se pueden incluir las animaciones de personaje estilo Duolingo |
| **Diseñador** | Ilustraciones para ejercicios | Crear imágenes para 30-50 palabras clave (ej: dibujo de "agua", "casa", "árbol") para el ejercicio ImageToWord | Sprint 3 | Sprint 4: el ejercicio ImageToWord no puede implementarse sin imágenes |

---

### ETAPA 2 — Enriquecimiento (Semanas por definir)

**Objetivo:** Ampliar contenido, agregar nuevos tipos de ejercicio y mejorar experiencia.

#### Sprint 4 (Semanas por definir): Nuevos ejercicios + Repaso espaciado

| Entregable | Descripción |
|-----------|-------------|
| Ejercicio ImageToWord | Ver imagen → seleccionar/escribir la palabra en Miraña |
| Ejercicio ListenAndSelect | Escuchar audio → seleccionar la traducción correcta |
| Repaso espaciado (SRS) | Algoritmo SM-2 para vocabulario personal (modelo UserVocabulary) |
| Sección "Sabías que..." | Dato cultural al final de cada lección | (*Opcional*)
| Animaciones de personaje | Integrar mascotas animadas del diseñador (Lottie): celebración, error, motivación, transiciones entre ejercicios — animaciones más complejas estilo duolingo |

#### Sprint 5 (Semanas por definir): Backend completo + Autenticación

| Entregable | Descripción |
|-----------|-------------|
| Auth funcional | Registro + login con JWT (email/contraseña) |
| Sincronización de progreso | Subir/descargar progreso entre dispositivos |
| API de cursos en producción | Desplegar el backend Fastify en un servidor real (ej: Railway, Render, VPS). La app pasa de tener contenido embebido localmente a poder descargar cursos, lecciones y ejercicios desde el servidor. Permite agregar o corregir contenido sin generar nuevo APK — la app consulta la API cuando hay internet y usa datos locales offline |
| Leaderboard básico | Ranking semanal entre usuarios de la comunidad |

#### Sprint 6 (Semanas por definir): Módulo 2 — Salud preventiva

| Entregable | Descripción |
|-----------|-------------|
| Vocabulario de salud | Nuevo contenido creado con equipo de salud + lingüista |
| Unidades de salud preventiva | Lecciones sobre conceptos de salud en Miraña |
| Ilustraciones médicas culturalmente apropiadas | Del diseñador |
| Notificaciones de repaso | Recordatorios push para mantener racha |

**Entregable Etapa 2:** App con 2 módulos (lengua + salud), 6 tipos de ejercicio, autenticación, y sincronización.

---

### ETAPA 3 — Escalamiento (Semanas por definir)

**Objetivo:** Módulos restantes de salud, analytics, y preparación para distribución.

#### Sprint 7-8 (Semanas por definir): Módulos 3-5 de salud

| Entregable | Descripción |
|-----------|-------------|
| Módulo 3: Nutrición | Vocabulario de alimentación y nutrición en Miraña |
| Módulo 4: Materno-infantil | Salud de madre e hijo |
| Módulo 5: Autocuidado | Hábitos de salud personal |
| Historias interactivas | Narrativas cortas en Miraña con ejercicios integrados |

#### Sprint 9 (Semanas por definir): Polish, testing, distribución

| Entregable | Descripción |
|-----------|-------------|
| Módulo 6: Saberes tradicionales | Conocimiento ancestral de salud |
| Testing E2E | Suite de pruebas automatizadas |
| Analytics | Integrar PostHog (herramienta de analytics privacy-friendly, auto-hospedable) para medir: usuarios activos diarios/semanales, lecciones completadas vs abandonadas, ejercicios con mayor tasa de error, módulos más usados, retención de rachas. Datos clave para el informe de impacto a MinCiencias |
| Monitoreo de errores | Integrar Sentry (herramienta de monitoreo gratuita) para detectar automáticamente cuando la app se cierra inesperadamente (crash), errores de JavaScript, y pantallas que fallan. Envía alertas al desarrollador con el detalle exacto del error (qué pantalla, qué acción, qué dispositivo) para corregirlo rápidamente vía OTA sin esperar reportes de los usuarios |
| Publicación Google Play Store | Generar el AAB (Android App Bundle — formato que exige Google para publicar), firmarlo con clave de producción, crear el listing en Play Store (nombre, descripción, capturas de pantalla, categoría "Educación", clasificación de contenido), y publicar la app para que cualquier usuario Android pueda descargarla desde la tienda |
| Documentación MinCiencias | Informe técnico de entregables |

**Entregable Etapa 3:** Aplicación completa con 6 módulos, publicada en Google Play Store (Android).

---


---

## 9. Decisiones arquitectónicas clave

| Decisión | ¿Qué significa? | ¿Por qué se eligió? | ¿Qué alternativa se descartó y por qué? |
|----------|-----------------|---------------------|----------------------------------------|
| **Monorepo con npm workspaces** | Todo el código del proyecto (servidor, app móvil, código compartido) vive en una sola carpeta/repositorio en GitHub, no en 3 repositorios separados | Si cambias un tipo de dato (ej: agregar un campo al usuario), lo cambias en un solo lugar y se refleja tanto en el servidor como en la app. Menos errores, menos confusión | Tener repositorios separados: más difícil mantener sincronizados, cada cambio requiere coordinar entre repos |
| **TypeScript end-to-end** | Se usa el mismo lenguaje de programación (TypeScript) tanto para la app como para el servidor | Un desarrollador puede trabajar en cualquier parte del proyecto sin cambiar de lenguaje. Si defines que un "ejercicio" tiene ciertos campos, TypeScript te avisa si cometes un error antes de ejecutar la app | Usar JavaScript sin tipos: no detecta errores hasta que la app está corriendo, más bugs en producción |
| **Clean Architecture en backend** | El código del servidor está organizado en capas separadas: las reglas del negocio (ej: "un usuario gana 10 XP por ejercicio correcto") no dependen de la base de datos ni del framework | Si mañana cambiamos de base de datos o de framework, solo se modifica una capa. Un nuevo desarrollador puede entender y modificar un módulo sin romper los demás | Código sin estructura clara: todo mezclado, difícil de entender, un cambio pequeño puede romper otra funcionalidad |
| **Zustand sobre Redux** | Zustand es la librería que maneja el "estado" de la app (qué pantalla se muestra, cuántos XP tiene el usuario, en qué ejercicio va). Es como la memoria de corto plazo de la app | Zustand requiere ~10 líneas de código para lo que Redux necesita ~50. Para un equipo pequeño con una app de complejidad media, Zustand es más rápido de implementar y más fácil de entender | Redux: más poderoso pero excesivamente complejo para este proyecto — más archivos, más código repetitivo, más tiempo de desarrollo |
| **expo-router sobre React Navigation** | expo-router organiza las pantallas de la app como archivos en carpetas. Quieres una pantalla de perfil → creas el archivo `profile.tsx` en la carpeta `app/` y automáticamente existe la ruta `/profile` | Más intuitivo: la estructura de archivos ES la navegación. Un desarrollador nuevo abre la carpeta y ve todas las pantallas del proyecto. No necesita buscar en archivos de configuración | React Navigation directo: requiere configurar cada ruta manualmente en archivos separados, más propenso a errores de navegación |
| **Fastify sobre Express** | Fastify es el framework del servidor (recibe peticiones de la app y responde con datos). Es como el "mesero" entre la app y la base de datos | Fastify es 2x más rápido que Express procesando peticiones, valida automáticamente que los datos lleguen en el formato correcto, y tiene soporte nativo de TypeScript | Express: más antiguo y popular pero más lento, requiere librerías adicionales para validación, TypeScript es añadido no nativo |
| **PostgreSQL sobre MongoDB** | PostgreSQL es la base de datos donde se guardan usuarios, cursos, lecciones, ejercicios, progreso, etc. Es una base de datos relacional (las tablas se conectan entre sí) | Los datos de la app están altamente conectados: un usuario tiene progreso, el progreso pertenece a una lección, la lección pertenece a una unidad, la unidad a un curso. PostgreSQL maneja estas relaciones de forma nativa y garantiza que los datos nunca queden inconsistentes | MongoDB: mejor para datos sin estructura fija, pero nuestros datos SÍ tienen estructura clara y relaciones entre sí |
| **Contenido local-first** | La app guarda todo el contenido (palabras, audios, ejercicios) en el celular del usuario. No necesita internet para funcionar después de la primera descarga | La comunidad Miraña está en el río Caquetá, Amazonas. No hay WiFi ni datos móviles confiables. Si la app dependiera de internet para cada lección, sería inusable. Esta es la restricción más importante del proyecto | App que requiere internet constante: imposible para la comunidad objetivo |
| **New Architecture habilitada** | React Native tiene dos "motores" internos: el antiguo y el nuevo (New Architecture). Nosotros usamos el nuevo, que es más rápido y eficiente | La librería de animaciones (react-native-reanimated v4) requiere la New Architecture para funcionar. Además, mejora el rendimiento general de la app en dispositivos de gama baja | Quedarse en Old Architecture: las animaciones no funcionarían, rendimiento inferior en dispositivos de la comunidad |
| **Solo Android** | La app se desarrolla, prueba y distribuye únicamente para celulares Android. No se hace versión para iPhone (iOS) | La comunidad Miraña usa dispositivos Android de gama baja-media. Desarrollar para iOS duplicaría el trabajo de testing y distribución sin beneficio real | Desarrollar para iOS también: doble trabajo sin usuarios objetivo, Apple cobra $99/año para publicar |
| **APK sobre AAB para testing** | Durante la fase de pruebas, se genera un archivo APK (instalable directo) en vez de AAB (formato de Play Store) | El APK se puede enviar por WhatsApp, Bluetooth, USB o SD card e instalar directamente en el celular sin necesitar Play Store ni internet. Esencial para llevar la app a la comunidad en campo | Solo AAB vía Play Store: requiere internet y cuenta Google |

---
