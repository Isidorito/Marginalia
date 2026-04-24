# Plan del Proyecto — Marginalia (App Android)

> Documento vivo: se irá actualizando conforme avancemos en el desarrollo.

**Fecha de inicio:** 22 de abril de 2026
**Estado actual:** 🟡 Fase 2 en curso — decidido continuar con Expo sin tunnel, pendiente reinstalación de Node y configuración de Git/GitHub.

---

## 📝 Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 22/04/2026 | Creación inicial del documento con objetivos, stack propuesto, fases y estructura de soporte. |
| 1.1 | 22/04/2026 | Agregada sección de información técnica con paths, cuentas y entorno. |
| 1.2 | 22/04/2026 | Fase 1 marcada como completada. |
| 1.3 | 22/04/2026 | Actualizadas versiones reales del entorno instalado tras completar Fase 2. |
| 2.0 | 23/04/2026 | Refactor mayor: nuevo marco de cumplimiento corporativo, reformulación de objetivos como desafío laboral, registro del incidente de ngrok, Fase 2 marcada en revisión, agregado link a documento de tecnologías rechazadas. |
| 2.1 | 23/04/2026 | Migración de documentación desde OneDrive a `C:\dev\marginalia\docs` reflejada en tabla de paths. Incorporado historial de cambios y sistema de versionado. |
| 2.2 | 23/04/2026 | Bitácora creada y referenciada en la lista de documentos del proyecto. |
| 2.3 | 23/04/2026 | Agregada sección "Definiciones base del proyecto" con requerimientos transversales (Git desde el inicio, documentación, bitácora, protocolo de seguridad, estructura de carpetas) reutilizables en futuros proyectos. |
| 2.4 | 24/04/2026 | Limpieza de referencias al nombre de la empresa en todos los documentos. Incorporado sistema de referencias genéricas (`name1`, `mail1`, etc.) para datos personales, con archivo privado `referencias.md` y `.gitignore`. Agregado a las definiciones base. |
| 2.5 | 24/04/2026 | Unificación de `user1` y `user2` en una sola referencia `user1` (los servicios online son case-insensitive para nombres de usuario). |
| 2.6 | 24/04/2026 | Agregadas tres reglas a las definiciones base: sugerencia preventiva de crear `referencias.md` + `.gitignore` desde el inicio de nuevos proyectos, razonamiento de case sensitivity al crear referencias, y principio explícito de honestidad en la comunicación. |
| 2.7 | 24/04/2026 | Fase 2 retomada (stack decidido: Expo sin tunnel). Eliminada referencia al proyecto `hola-mundo` de los paths. Tabla de tareas de Fase 2 actualizada con las pendientes reales. |
| 2.8 | 24/04/2026 | Node.js v24.15.0 reinstalado correctamente. Tabla de entorno y tareas de Fase 2 actualizadas. |
| 2.9 | 24/04/2026 | Agregada sección "Acciones personalizadas" a definiciones base. Primera acción registrada: `accion1` (presentar todos los archivos del proyecto en su versión actual). |
| 2.10 | 24/04/2026 | Sanitización del lenguaje sobre el incidente de ngrok: reemplazadas menciones específicas a los mecanismos de remediación del empleador ("cuarentena", "acceso a internet limitado", "día hábil perdido") por descripciones genéricas que preservan el aprendizaje sin exponer procedimientos internos. |
| 2.11 | 24/04/2026 | Ampliada la sección "Control de versiones (Git)" en definiciones base: mención de `.gitattributes` desde el inicio, convención Conventional Commits explicitada, rama principal `main` como estándar. |
| 2.12 | 24/04/2026 | Repositorio GitHub creado como público (registrado en decisiones). Fortalecida la regla de sanitización en definiciones base para hacer explícita la premisa de visibilidad pública y la revisión pre-commit. |
| 2.13 | 24/04/2026 | Agregada sección "Flujo de trabajo: crítica post-commit" a las definiciones base. Los errores se corrigen en commits subsiguientes (no en revisiones silenciosas), generando un log auditable que es parte del valor del ejercicio. |

---

## 📐 Definiciones base del proyecto

> Requerimientos transversales que aplican desde el día uno del proyecto, independientemente de la fase. Esta sección sirve de referencia para iniciar futuros proyectos con los mismos principios sin tener que descubrirlos sobre la marcha.

### Control de versiones (Git)

**Desde el inicio del proyecto** se usa Git para versionar tanto el código como la documentación. No se espera a tener código para inicializar el repositorio.

- **Carpeta raíz del repositorio:** la raíz del proyecto (en este caso `C:\dev\marginalia`).
- **Inclusiones:** código de la app, documentación (`docs/`), archivos de configuración.
- **Exclusiones (`.gitignore`):** `node_modules/`, archivos temporales, credenciales, builds.
- **Normalización de saltos de línea (`.gitattributes`):** archivo que se agrega al inicio del proyecto para definir cómo Git debe tratar los finales de línea en distintos sistemas operativos (LF vs CRLF). Evita warnings recurrentes y garantiza consistencia cuando el proyecto se clona en entornos mixtos (Windows / Linux / macOS).
- **Frecuencia de commits:** al cierre de cada sesión como mínimo, y en cualquier momento que un cambio significativo esté completo.
- **Convención de mensajes de commit:** mensaje descriptivo en tiempo presente, siguiendo el estándar **Conventional Commits**. Prefijos comunes: `feat:` (nueva funcionalidad), `fix:` (corrección), `docs:` (documentación), `chore:` (setup o mantenimiento), `refactor:` (reorganización sin cambios de comportamiento). Evitar tildes en los mensajes por compatibilidad con terminales que no las renderizan bien.
- **Rama principal:** `main` (no `master`). Si Git genera `master` por defecto al inicializar, se renombra con `git branch -M main`. Configurar también `git config --global init.defaultBranch main` para futuros proyectos.
- **Remoto:** GitHub, repositorio creado al inicio del desarrollo (aunque sea privado). Actúa también como respaldo en la nube.

### Documentación

- Todo documento usa formato Markdown (`.md`).
- Todo documento lleva un historial de cambios con versionado semántico simple (1.0 inicial, 1.x para cambios menores, x.0 para refactors mayores).
- La documentación vive bajo `docs/` dentro del repositorio principal.
- Los documentos se actualizan al cierre de cada sesión si corresponde.

### Bitácora y métricas

- Existe un documento `05_bitacora.md` con registro sesión por sesión.
- Cada sesión registra tiempo invertido, bloqueos, avances y métricas predefinidas.
- **Timestamp de sesiones:** se infiere del flujo de la conversación. El primer mensaje del día marca el inicio de la sesión del día y cierra la sesión anterior.

### Protocolo de seguridad en entornos corporativos

- Antes de instalar o ejecutar cualquier herramienta, aplicar el protocolo de validación (ver sección "Marco de trabajo — Cumplimiento corporativo").
- Mantener un documento de tecnologías rechazadas (`04_tecnologias_rechazadas.md`) con justificaciones.

### Sistema de referencias para datos personales

> Práctica que protege datos personales cuando el proyecto se sube a un repositorio público.

**Premisa fuerte en este proyecto:** el repositorio es público. Cualquier dato que llegue al repositorio es visible para cualquier persona en internet. Toda la documentación debe estar sanitizada antes de cada push.

- Todos los datos personales (nombres, emails, usuarios, paths con nombre de usuario, tokens, IPs, etc.) se reemplazan en la documentación pública por **referencias genéricas** con formato `<objeto><número secuencial>`. Ejemplos: `name1`, `mail1`, `mail2`, `user1`, `path1`, `url1`, `ip1`.
- El mapeo de cada referencia a su valor real vive en un único archivo privado: `referencias.md`.
- Ese archivo **se incluye en `.gitignore`** para que nunca se suba al repositorio remoto.
- Al agregar una nueva referencia, se asigna el siguiente número secuencial disponible para ese tipo.
- Git mantiene el nombre y email reales a nivel local (para firmar commits), pero esos datos no aparecen en la documentación del repo.
- **Desde el inicio de cualquier proyecto nuevo**, se sugiere la creación de `referencias.md` y su inclusión en `.gitignore`, aunque aún no haya datos que referenciar. Es más fácil nacer con esa estructura que agregarla cuando ya hay datos filtrados.
- **Antes de cada commit** (especialmente en proyectos públicos), revisar el diff para verificar que no se esté filtrando ningún dato personal, procedimiento interno del empleador, o información sensible.

### Naturaleza del dato — case sensitivity

- Al crear una referencia, razonar si el dato real es **case-sensitive** (las mayúsculas y minúsculas importan) o **case-insensitive** (dan igual).
- Ejemplos de datos **case-insensitive**: nombres de usuario en servicios online (GitHub, Expo, la mayoría de plataformas), direcciones de email.
- Ejemplos de datos **case-sensitive**: tokens de API, paths en sistemas Linux, contenido de variables de entorno, contraseñas.
- Si el dato es case-insensitive, se trata como un único valor aunque el usuario lo escriba con distintas capitalizaciones. Dos variantes no son dos referencias distintas.
- Si el dato es case-sensitive, cada variante distinta es una referencia separada.

### Honestidad y comunicación

> Principio no negociable del proyecto, más allá del registro profesional o informal que tenga la conversación.

- **No inventar explicaciones cuando no se sabe algo.** Decir directamente "no lo sé" o "no estoy seguro" es siempre preferible a dar una respuesta fabricada que suene razonable.
- **No inventar limitaciones técnicas** para evitar conversaciones incómodas o decisiones que corresponden al usuario. Si un tema requiere decisión del usuario, se lo plantea abiertamente.
- **No disfrazar decisiones como hechos.** Si algo es una recomendación o interpretación, se presenta como tal, no como verdad técnica absoluta.
- **Si se detecta un error propio, se reconoce explícitamente y sin rodeos.** El registro informal de la conversación no reduce este estándar.
- El contexto corporativo y la naturaleza del proyecto (documentación que puede ser leída por terceros) hacen que este principio sea especialmente relevante desde el primer día, no algo a construir con el tiempo.

### Flujo de trabajo: crítica post-commit (auditoría honesta)

> Método de trabajo adoptado específicamente porque el repositorio es público y el ejercicio analiza la experiencia de vibecoding. Busca que los errores cometidos por la IA o el usuario queden visibles y auditables, no escondidos en revisiones previas al commit.

- **Los archivos se comitean tal como se generan**, sin revisiones extensivas previas por parte del usuario.
- **La revisión crítica ocurre después del commit**, no antes. Si se detectan problemas, se corrigen en commits subsiguientes con mensajes descriptivos que explican qué estaba mal y qué se arregló.
- El historial de Git se convierte así en un **log auditable** de errores y correcciones, que forma parte del valor analítico del ejercicio.
- Se evita explícitamente el patrón de "arreglar silenciosamente en memoria" antes de que los cambios lleguen al repositorio remoto.
- Excepción razonable: errores de sintaxis flagrantes o datos personales filtrados deben corregirse antes del commit, porque no son "errores analíticos" sino fallas operativas.

### Acciones personalizadas

> Atajos verbales que el usuario puede usar en la conversación para desencadenar operaciones predefinidas, sin tener que explicar qué quiere cada vez.

**Formato del nombre:** `<palabra clave corta><número secuencial>`, en minúsculas. Las variaciones menores (acentos, tildes, mayúsculas) se interpretan como el mismo comando. Las comillas alrededor no son parte del nombre.

**Acciones definidas actualmente:**

| Acción | Aliases aceptados | Qué hace |
|--------|-------------------|----------|
| `accion1` | `acción1`, `Accion1`, `Acción1` | Presentar todos los archivos del proyecto en su versión más actualizada, listos para descargar. |

**Cómo se agregan nuevas acciones:** cuando el usuario proponga un atajo nuevo, se le asigna el siguiente número secuencial disponible y se registra acá con una descripción clara del comportamiento esperado.

### Estructura mínima de carpetas

```
<proyecto>/
├── docs/                ← documentación (.md)
├── src/ o app/          ← código fuente
├── .gitignore
└── README.md            ← descripción breve del proyecto
```

---

## 🎯 Objetivos generales

1. **Objetivo principal:** Aprender **vibecoding** (desarrollo asistido por IA como colaborador) como parte de un desafío planteado en el contexto laboral.
2. **Objetivo secundario:** Analizar las **dificultades, beneficios y contras** del vibecoding, especialmente en un entorno corporativo real.
3. **Objetivo entregable:** Una app Android funcional y presentable que sirva como demostración del ejercicio.
4. **Plataforma objetivo:** Android (requisito del desafío — el formato de app web fue descartado deliberadamente por ser demasiado directo para soluciones simples como esta).
5. **Nivel de experiencia inicial:** Sin experiencia previa en programación.

---

## 🛡️ Marco de trabajo — Cumplimiento corporativo

> Esta sección define el marco dentro del cual opera todo el proyecto. Lo que aprendamos acá es, en sí mismo, parte del análisis que se espera del ejercicio.

### Contexto

El desarrollo se realiza en una laptop corporativa, con sistemas de seguridad activos (Microsoft Defender for Endpoint entre otros). El departamento de IT está alineado con la iniciativa general de aprendizaje pero no es consultado proactivamente sobre cada herramienta — actúan cuando detectan eventos de seguridad.

### Principio rector

**Toda herramienta, comando o acción técnica se valida antes de ejecutarse.** Aprendimos en carne propia el costo de no hacerlo: aproximadamente un día de operatividad perdida tras la activación de controles de seguridad por la descarga automática de una herramienta de tunneling (ngrok).

### Protocolo de validación

Antes de ejecutar cualquier comando que instale software o descargue contenido, se debe explicitar:

1. **Qué es** la herramienta (nombre, autor/empresa, propósito).
2. **Qué descarga** al ejecutarse, incluyendo dependencias transitivas y binarios descargados en tiempo de ejecución.
3. **Qué conexiones de red** genera (locales, a internet, a qué dominios).
4. **Si abre puertos** o servicios en background.
5. **Alternativas más conservadoras** cuando existan.

Si algo genera dudas, no se ejecuta y se discute primero.

### Lecciones ya aprendidas

- Las herramientas de **tunneling reverso** (ngrok, localtunnel, serveo) son disparadores seguros de alertas corporativas y no se usan bajo ningún concepto.
- Los proyectos de código no deben vivir en carpetas sincronizadas por OneDrive (causa builds corruptos y errores `spawn UNKNOWN`).
- Las redes Wi-Fi deben estar clasificadas como "Privadas" en Windows para que las reglas de firewall local funcionen.
- Algunos teléfonos (Xiaomi/MIUI) requieren configuración adicional de permisos para que apps de desarrollo puedan recibir conexiones de red local.

Ver `04_tecnologias_rechazadas.md` para la lista detallada de herramientas descartadas y sus motivos.

---

## 🔧 Información técnica del proyecto

> Sección de referencia rápida con datos importantes del proyecto. Se actualiza conforme avancemos.

### 📁 Paths (rutas de archivos y carpetas)

| Elemento | Ruta | Estado |
|----------|------|--------|
| Documentación | `C:\dev\marginalia\docs` | ✅ Migrada desde OneDrive el 23/04/2026 |
| Carpeta raíz de proyectos de código | `C:\dev` | ✅ Creada |
| Código de la app principal | `C:\dev\marginalia` | ⚪ Aún no creada — se crea al inicio de la Fase 3 |

### 🔑 Cuentas y servicios

| Servicio | Usuario / Email | Notas |
|----------|-----------------|-------|
| GitHub | `user1` / `mail1` | Para guardar el código |
| Expo | `user1` / `mail2` | Para pruebas y build de la app |
| Google Play Console | *(pendiente — Fase 5)* | Solo si decidimos publicar |

> 📌 Las referencias (`user1`, `mail1`, etc.) se resuelven consultando `referencias.md` (archivo local, no versionado en Git).

> ⚠️ **Importante:** Nunca anotar contraseñas en este archivo. Usar un gestor de contraseñas (por ejemplo el que ya tengas en el navegador o uno dedicado como Bitwarden o 1Password).

### 💻 Entorno de desarrollo

| Herramienta | Versión | Estado actual |
|-------------|---------|---------------|
| Node.js | v24.15.0 | ✅ Reinstalado el 24/04/2026 |
| npm | 11.12.1 | ✅ (viene con Node) |
| npx | 11.12.1 | ✅ (viene con Node) |
| Git | 2.53.0.windows.3 | ✅ Instalado |
| Visual Studio Code | 1.117.0 (user setup) | ✅ Instalado |
| Expo CLI | — | ⚪ Pendiente (se instalará vía `npx create-expo-app` al crear el proyecto) |

**Extensiones de VS Code instaladas:**
- ES7+ React/Redux/React-Native snippets ✅
- Prettier - Code formatter ✅
- ESLint ✅
- React Native Tools ✅
- GitLens ✅
- Error Lens ✅
- Auto Rename Tag ✅
- Spanish Language Pack ✅

**Configuración de Git:**
- user.name: `name1`
- user.email: `mail1`

### 📱 Dispositivo de pruebas

| Dato | Valor |
|------|-------|
| Modelo del teléfono Android | *(pendiente — completar)* |
| Versión de Android | 15 |
| App Expo Go instalada | ✅ |

### 🌐 Enlaces importantes

> Aquí iremos añadiendo links a repositorios, documentación relevante, etc.

- *(pendiente — se irá completando)*

---

## 🛠️ Stack tecnológico

- **Framework:** React Native con Expo (permite Android + iOS con el mismo código)
- **Editor de código:** Visual Studio Code
- **Lenguaje:** JavaScript / TypeScript (iremos viendo según avancemos)
- **Control de versiones:** Git + GitHub
- **Pruebas en dispositivo:** App Expo Go en el teléfono Android

---

## 📋 Fases del proyecto

### ✅ Fase 1 — Definición del proyecto
**Estado:** 🟢 Completada

**Objetivo:** Convertir la idea en una especificación clara antes de escribir código.

**Tareas:**
- [x] Describir el problema que resuelve la app
- [x] Definir las funcionalidades principales (qué debe poder hacer el usuario)
- [x] Identificar si la app necesita guardar datos y de qué tipo
- [x] Definir si requiere conexión a internet
- [x] Listar las pantallas que tendrá la app
- [x] Boceto o descripción del diseño visual
- [x] Definir alcance de la versión mínima (MVP)
- [x] Definir modelo de navegación

**Entregable:** Documento de especificación de la app (`02_especificacion_de_la_app.md`). ✅

**Pendientes menores (no bloquean avance):** detalles finos de UX a refinar durante la Fase 3, y elección del nombre definitivo antes de la Fase 5.

---

### ⚠️ Fase 2 — Preparación del entorno
**Estado:** 🟡 En curso (nuevamente) — originalmente completada el 22/04/2026, revertida parcialmente el 23/04/2026 por incidente de seguridad. Retomada el 24/04/2026 con stack decidido.

**Objetivo:** Dejar la computadora lista para desarrollar.

**Tareas:**
- [x] Instalar editor de código (VS Code)
- [x] Crear cuenta en GitHub
- [x] Instalar Git y configurarlo
- [x] Instalar Expo Go en el teléfono Android
- [x] Crear cuenta en Expo
- [x] Reinstalar Node.js (24/04/2026)
- [ ] Inicializar repositorio Git en `C:\dev\marginalia`
- [ ] Crear repositorio remoto en GitHub y conectarlo
- [ ] Verificar que todo funciona con un proyecto genérico de prueba (sin usar flags peligrosas como `--tunnel`)

**Decisión técnica de stack (24/04/2026):**
Continuar con React Native + Expo, **sin usar modo tunnel bajo ningún concepto**. Se acepta el riesgo residual a cambio del ciclo ágil de iteración que habilita para el aprendizaje de vibecoding.

**Incidente del 23/04/2026:**
Durante el troubleshooting de conexión PC↔teléfono, se ejecutó `npx expo start --tunnel`, lo que desencadenó la descarga automática de `ngrok` (herramienta de tunneling reverso). Los sistemas de seguridad detectaron la descarga y activaron controles automatizados. La remediación requirió aproximadamente un día de trabajo y se desinstaló Node.js manualmente para recuperar la operatividad.

**Entregable:** Entorno de desarrollo funcional y seguro para el contexto corporativo.

---

### ⏳ Fase 3 — Primera versión funcional (MVP)
**Estado:** ⚪ Pendiente

**Objetivo:** Tener una versión muy básica de la app funcionando en el teléfono.

**Tareas:**
- [ ] Crear el proyecto inicial
- [ ] Construir la pantalla principal
- [ ] Implementar la funcionalidad más importante
- [ ] Probar en el teléfono

**Entregable:** App mínima funcional instalable en el teléfono vía Expo Go.

---

### ⏳ Fase 4 — Iteración y funcionalidades
**Estado:** ⚪ Pendiente

**Objetivo:** Añadir las demás funcionalidades de forma incremental.

**Tareas:**
- [ ] (Se definirán una vez completada la Fase 1)

**Entregable:** App con todas las funcionalidades planeadas.

---

### ⏳ Fase 5 — Pulido y publicación (opcional)
**Estado:** ⚪ Pendiente

**Objetivo:** Preparar la app para uso real y, si se desea, publicarla.

**Tareas:**
- [ ] Revisar diseño e interfaz
- [ ] Corregir errores finales
- [ ] Crear íconos y pantalla de carga
- [ ] (Opcional) Publicar en Google Play Store
- [ ] (Opcional) Publicar en App Store

**Entregable:** App publicada o lista para distribución.

---

## 📚 Glosario

> Aquí iremos añadiendo términos técnicos con su explicación conforme aparezcan.

- **Framework:** Un conjunto de herramientas y código ya hecho que te sirve de base para construir aplicaciones sin empezar desde cero.
- **React Native:** Un framework que permite crear apps para Android e iPhone usando un solo código.
- **Expo:** Una plataforma que facilita el uso de React Native, especialmente para principiantes.
- **MVP (Minimum Viable Product):** Producto Mínimo Viable — la versión más simple de la app que ya hace lo esencial.
- **Git:** Sistema para guardar versiones del código y poder volver atrás si algo sale mal.
- **GitHub:** Servicio online para guardar proyectos que usan Git, como una "nube" para código.

---

## 📝 Registro de decisiones

> Aquí anotaremos decisiones importantes que tomemos durante el proyecto, con el motivo.

| Fecha | Decisión | Motivo |
|-------|----------|--------|
| 22/04/2026 | Usar React Native con Expo | Permite desarrollar para Android e iOS al mismo tiempo, y es amigable para principiantes |
| 22/04/2026 | Enfoque "vibe coding" (desarrollo asistido por IA) | Alinea con el objetivo de aprender a usar IA efectivamente |
| 23/04/2026 | NO usar Expo tunnel (`--tunnel`) bajo ningún concepto | Descarga ngrok automáticamente, lo que activó controles de seguridad. Ver `04_tecnologias_rechazadas.md` |
| 23/04/2026 | Establecer protocolo de validación de herramientas antes de ejecutar | Lección directa del incidente; ver sección "Marco de trabajo" |
| 23/04/2026 | Unificar documentación y código bajo `C:\dev\marginalia\` | Facilita respaldo unificado en GitHub. Decisión pendiente de ejecución |
| 23/04/2026 | Reevaluar stack técnico antes de reinstalar Node | No repetir instalaciones hasta tener certeza del camino correcto |
| 24/04/2026 | Repositorio GitHub **público** | Al ser entregable del ejercicio laboral, la visibilidad pública facilita compartirlo como portfolio. Implica que toda la documentación debe estar sanitizada (sin datos personales, sin identificación del empleador, sin procedimientos internos) antes de cada push. |

---

## 🗂️ Documentos del proyecto

**Documentación pública (versionada en Git):**
- `01_plan_del_proyecto.md` — este documento (plan general, estado, decisiones)
- `02_especificacion_de_la_app.md` — especificación funcional de Marginalia
- `03_instalacion_del_entorno.md` — instrucciones detalladas de preparación del entorno + troubleshooting
- `04_tecnologias_rechazadas.md` — herramientas descartadas y por qué
- `05_bitacora.md` — registro sesión por sesión con métricas del proceso de vibecoding

**Archivos de configuración:**
- `.gitignore` — lista de archivos y carpetas que Git debe ignorar (incluye `referencias.md`)

**Archivos privados (NO versionados — solo en la máquina local):**
- `referencias.md` — mapeo de referencias genéricas a valores reales (datos personales)

---

## 💬 Notas

- El proyecto no tiene fecha límite; el ritmo se ajusta al tiempo disponible.
- La documentación se actualiza al final de cada sesión de trabajo.
