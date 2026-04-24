# Bitácora del Proyecto — Marginalia

> Registro sesión por sesión del avance del proyecto. Incluye métricas cuantitativas, eventos relevantes y aprendizajes. Esta bitácora es parte central del entregable del ejercicio: permite analizar retrospectivamente la experiencia de vibecoding con datos concretos.

**Inicio del proyecto:** 22 de abril de 2026

---

## 📝 Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 23/04/2026 | Creación del documento con la estructura de métricas acordada, y registro retroactivo de las sesiones del 22/04 y 23/04. |
| 1.1 | 23/04/2026 | Ajustes metodológicos: métrica de código (% IA y líneas) solo aplica desde fase de build; timestamps por inferencia del flujo de conversación. |
| 1.2 | 24/04/2026 | Limpieza de referencias al nombre de la empresa. |
| 1.3 | 24/04/2026 | Referencia al proyecto de prueba `hola-mundo` generalizada a "proyecto genérico de prueba", ya que el proyecto específico fue eliminado. |
| 1.4 | 24/04/2026 | Sanitización del lenguaje sobre el incidente de ngrok y renombrado de métrica "Incidentes corporativos" a "Incidentes de seguridad". |
| 1.5 | 24/04/2026 | Agregada métrica "Cantidad de tokens consumidos" a las métricas del proceso de vibecoding. Incorporada a las tablas retroactivas, dashboard y template. |

---

## 📐 Métricas que registramos

Cada sesión se registra con los siguientes datos:

**Métricas del proceso de vibecoding:**
- **Tiempo invertido** (en minutos). Cuánto duró la sesión de trabajo efectivo.
- **Iteraciones hasta completar cada tarea clave.** 1 iteración = salió al primer intento; N iteraciones = hubo que reintentar N veces.
- **Porcentaje de código generado por IA.** El objetivo del desafío es 100% IA; esta métrica registra si se respeta o cuándo se sale de ese marco. **Solo aplica a partir de la fase de build.** Antes de que exista código, esta métrica se marca como N/A porque medirla no tiene sentido.
- **Cantidad de prompts** enviados en la sesión. Proxy grueso de la "cantidad de intercambio" con la IA. Valores altos con progreso bajo indican fricción.
- **Cantidad de tokens consumidos** (entrada + salida) en la sesión. Métrica relevante para estimar el costo real del desarrollo asistido por IA en un contexto corporativo. No mide calidad del trabajo pero sí el consumo efectivo del recurso. Se estima a partir de la interfaz si está disponible, o se aproxima en base a la longitud del intercambio.
- **Bloqueos significativos.** Lista de problemas que detuvieron el avance; qué los causó y cómo se resolvieron.

**Métricas del producto:**
- **Funcionalidades del MVP completadas** (acumulativo). Total: 14 requisitos funcionales definidos en la especificación.
- **Pantallas funcionales** (acumulativo). Total: 5 pantallas planeadas.
- **Bugs abiertos vs. cerrados** (acumulativo).
- **Líneas de código totales** (acumulativo). Dato grueso, no indicador de calidad. **Solo aplica a partir de la fase de build.**

### Convenciones de registro

**Timestamp de sesiones — por inferencia.** No se piden ni registran horas exactas con timestamp formal. En su lugar, se infiere del flujo natural de la conversación:

- El primer mensaje de un día marca el **inicio** de la sesión de ese día.
- El último mensaje del día anterior marca el **cierre** de la sesión anterior (retroactivamente).

Esto elimina la fricción de pedir timestamps explícitos y funciona bien cuando las sesiones son bloques continuos de trabajo.

**Fases sin código (Fase 1 y Fase 2).** Durante las fases de definición e instalación de entorno, las métricas de código (porcentaje generado por IA y líneas totales) se registran como N/A. Estas métricas empiezan a medirse cuando arranca la **fase de build** (Fase 3 en adelante), que es cuando existe código propiamente dicho.

---

## 📅 Sesión 1 — 22 de abril de 2026

### Resumen
Primera sesión del proyecto. Se cubrió la Fase 1 completa (definición de la app) y la Fase 2 casi completa (instalación del entorno). El ritmo fue muy productivo gracias a la naturaleza conversacional del trabajo, sin código todavía.

### Avances
- Estructura de documentación inicial creada.
- Plan del proyecto definido con 5 fases.
- Especificación de la app Marginalia completada casi íntegramente.
- Entorno de desarrollo instalado y verificado:
  - Node.js v24.15.0 + npm 11.12.1
  - Git 2.53.0
  - VS Code 1.117.0 con 8 extensiones
  - Cuentas de GitHub y Expo creadas
  - Expo Go instalado en teléfono Android
  - Proyecto genérico de prueba creado para verificar el entorno

### Bloqueos significativos
1. **Conflicto con OneDrive corporativo** durante creación del proyecto → proyecto movido a `C:\dev\`.
2. **Red Wi-Fi clasificada como Pública por Windows** → firewall bloqueaba el puerto 8081 → reclasificada como Privada.
3. **Expo mostrando `127.0.0.1` en vez de la IP real** → resuelto con variable de entorno `REACT_NATIVE_PACKAGER_HOSTNAME`.
4. **Restricciones de teléfono Xiaomi** → fricción documentada aunque se terminó resolviendo con los puntos anteriores.

### Métricas

| Métrica | Valor |
|---------|-------|
| Tiempo invertido | No medido con precisión (estimado: varias horas) |
| Iteraciones hasta completar tarea principal | Fase 1: 1 iteración conceptual. Fase 2: múltiples iteraciones por bloqueos técnicos. |
| % código generado por IA | N/A — fase sin código |
| Cantidad de prompts | No medida retroactivamente |
| Cantidad de tokens consumidos | No medida retroactivamente |
| Funcionalidades MVP completadas | 0 / 14 |
| Pantallas funcionales | 0 / 5 |
| Bugs abiertos / cerrados | 0 / 0 |
| Líneas de código totales | N/A — fase sin código |

### Observaciones / lecciones
- La fase de definición previa al código es muy productiva vía diálogo con IA. Buenas preguntas sostenidas producen una especificación sólida en poco tiempo.
- Entornos corporativos generan fricción técnica significativa que no aparece en tutoriales estándar — documentarlas tiene valor.

---

## 📅 Sesión 2 — 23 de abril de 2026

### Resumen
Sesión dedicada principalmente a **gestionar las consecuencias de un incidente de seguridad corporativa** derivado de la sesión anterior, y a replantear el marco de trabajo. No hubo avance en el desarrollo de la app en sí, pero sí avances importantes en la gobernanza del proyecto.

### Avances
- Migración de documentación desde OneDrive hacia `C:\dev\marginalia\docs`.
- Establecimiento de un **protocolo de validación de herramientas** antes de instalar o ejecutar nada.
- Creación del documento `04_tecnologias_rechazadas.md` con justificaciones.
- Refactor del plan del proyecto para incorporar el marco de cumplimiento corporativo.
- Clarificación conceptual sobre la diferencia entre React, React Native, Node y Android Studio (entendimiento del usuario).
- Implementación de sistema de versionado y creación de esta bitácora.

### Bloqueos significativos
1. **Incidente de seguridad derivado de ngrok.** El comando `npx expo start --tunnel` sugerido en la sesión anterior descargó ngrok automáticamente, activando los controles de seguridad del entorno. La remediación implicó revertir parte del entorno instalado y requirió aproximadamente un día de trabajo para recuperar la operatividad.
2. **Decisión técnica bloqueante.** La decisión de seguir con Expo (sin tunnel) o cambiar a Android Studio está pendiente y bloquea el resto del proyecto hasta resolverse.
3. **Reinstalación de Node pendiente.** No se reinstala hasta haber decidido el stack para evitar un nuevo ciclo de instalación innecesario.

### Métricas

| Métrica | Valor |
|---------|-------|
| Tiempo invertido | No medido con precisión |
| Iteraciones hasta completar tarea principal | N/A — sesión de gobernanza, no de construcción |
| % código generado por IA | N/A — fase sin código |
| Cantidad de prompts | No medida retroactivamente |
| Cantidad de tokens consumidos | No medida retroactivamente |
| Funcionalidades MVP completadas | 0 / 14 |
| Pantallas funcionales | 0 / 5 |
| Bugs abiertos / cerrados | 0 / 0 (incidente de ngrok no cuenta como bug de la app) |
| Líneas de código totales | N/A — fase sin código |

### Observaciones / lecciones
- **El costo de no validar antes de ejecutar es real y alto.** Un comando sugerido con una flag aparentemente inocua resultó en un día perdido.
- **La IA no aplica por defecto filtros de contexto corporativo.** Las sugerencias tienden a ser técnicamente correctas para un desarrollador promedio en un entorno sin restricciones. El usuario debe aplicar criterios que la IA no aplica.
- **La documentación exhaustiva protege.** El hecho de tener todo documentado permitió recuperar el contexto completo en segundos tras el incidente y explicar qué pasó con precisión.
- **Este tipo de eventos son parte del valor del ejercicio.** No son fracasos, son datos para el informe final.

---

## 📊 Dashboard acumulativo

Estado al cierre de la última sesión registrada (23/04/2026):

| Métrica | Valor actual |
|---------|--------------|
| Sesiones totales | 2 |
| Tiempo invertido total | No medido (a partir de sesión 3 se mide) |
| Tokens consumidos totales | No medido (a partir de sesión 3 se mide) |
| Fase actual | Fase 2 (en revisión) |
| Funcionalidades MVP completadas | 0 / 14 (0%) |
| Pantallas funcionales | 0 / 5 (0%) |
| Líneas de código | N/A — fase sin código |
| Bugs abiertos | 0 |
| Incidentes de seguridad | 1 (ngrok, 23/04/2026) |
| Herramientas descartadas | Ver `04_tecnologias_rechazadas.md` |

---

## 📋 Template para próximas sesiones

Cada sesión se registra con esta estructura:

```markdown
## 📅 Sesión N — fecha

### Resumen
[2-3 líneas sobre qué se hizo y el estado al cierre]

### Avances
- [Lista de cosas completadas]

### Bloqueos significativos
[Problemas que aparecieron, causa, resolución]

### Métricas

| Métrica | Valor |
|---------|-------|
| Tiempo invertido | X minutos (inferido del flujo de conversación) |
| Iteraciones hasta completar tarea principal | N |
| % código generado por IA | X% (o N/A si aún no hay código) |
| Cantidad de prompts | N |
| Cantidad de tokens consumidos | N |
| Funcionalidades MVP completadas | X / 14 |
| Pantallas funcionales | X / 5 |
| Bugs abiertos / cerrados | X / Y |
| Líneas de código totales | N (o N/A si aún no hay código) |

### Observaciones / lecciones
[Aprendizajes, reflexiones, cosas a tener en cuenta en futuras sesiones]
```
