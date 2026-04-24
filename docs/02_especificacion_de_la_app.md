# Especificación de la App

**Fecha:** 22 de abril de 2026
**Estado:** ✅ Especificación completa — decisiones estratégicas cerradas, quedan detalles finos de UX a refinar durante la implementación

---

## 📝 Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 22/04/2026 | Creación inicial con resumen, pantallas, modelo de datos, requisitos funcionales y no funcionales, preguntas abiertas. |
| 1.1 | 22/04/2026 | Confirmación de definiciones tras revisión: libro y nota actualizados, exportar/importar, alcance fuera del MVP ampliado (Reddit, grupos). |
| 1.2 | 22/04/2026 | Navegación de sección de notas definida (ambas entradas: global y por libro). |
| 1.3 | 22/04/2026 | "Marginalia" como nombre provisional (tras detectar app existente en App Store). Agregada sección de ideas para nombre definitivo. |
| 1.4 | 22/04/2026 | Herramientas de marcado (3 tipos con implementación incremental), orden de notas, múltiples notas por foto, creación de libro desde captura, formato de backup. |
| 1.5 | 22/04/2026 | Refinamiento del flujo: dos botones "Guardar" y "Nota nueva", número de página destacado pero no obligatorio. |
| 1.6 | 22/04/2026 | Decisión de navegación: cámara como home con íconos en esquina (minimalista). Detalles de UX finos identificados como pendientes. |

---

## 📖 Resumen

Una app móvil para tomar notas sobre libros físicos. El usuario fotografía una página del libro que está leyendo, opcionalmente marca una oración en la imagen, agrega un comentario escrito, asocia la nota a un libro y la guarda. Más tarde puede consultar y editar sus notas, organizadas por libro.

**Nombre de trabajo:** Marginalia ⚠️ *(provisional — usado internamente durante el desarrollo. Existe ya una app llamada "Marginalia: Book Quotes" en el App Store que hace algo muy similar, por lo que se debe elegir un nombre definitivo diferente antes de publicar. Ver sección "Ideas para nombre definitivo" más abajo.)*

---

## 🎯 Principio de diseño fundamental

> **La app NO debe cortar la dinámica de lectura.**

Toda decisión de diseño, interfaz y funcionalidad se evaluará contra este principio. Si algo añade un paso innecesario, se replantea o se elimina. Rapidez y mínima fricción por encima de todo.

---

## 👤 Usuario objetivo

Lector de libros físicos que quiere capturar ideas, citas o reflexiones mientras lee, sin interrumpir demasiado el flujo de lectura.

---

## ✨ Flujo principal (camino feliz)

Este es el flujo que debe ser **rapidísimo**:

1. Usuario abre la app.
2. Ve inmediatamente la cámara lista, en una **sección** de la pantalla (no a pantalla completa).
3. Toma la foto de la página.
4. Aparece un panel con los campos de la nota y las herramientas de marcado.
5. (Opcional) Marca la imagen con una de las tres herramientas disponibles. La herramienta usada la última vez aparece preseleccionada.
6. (Opcional) Ingresa el número de página.
7. Escribe el comentario (obligatorio).
8. Selecciona el libro al que pertenece la nota (o crea uno nuevo desde ahí).
9. Elige entre dos botones:
   - **Guardar** → se guarda la nota y se vuelve a la cámara lista para otra captura distinta.
   - **Nota nueva** → se guarda la nota actual e inmediatamente se reinicia el flujo en el paso 4 con la misma foto limpia (para agregar otra nota sobre la misma imagen).

**Tiempo objetivo:** idealmente menos de 20-30 segundos desde abrir la app hasta guardar una nota.

---

## 📱 Pantallas de la app

### 1. Pantalla principal — Captura rápida
**Es la pantalla que se abre por defecto al iniciar la app.** Sigue un enfoque minimalista: la cámara es el centro de la experiencia, y las otras secciones se acceden desde íconos discretos.

Contenido:
- Visor de cámara en un recuadro (no a pantalla completa)
- Botón para disparar la foto
- Dos íconos pequeños en una esquina (ubicación exacta y diseño a definir) que dan acceso a:
  - Sección de libros (ícono sugerido: biblioteca/libro)
  - Sección de notas (ícono sugerido: nota/hoja)
- Sin barra de navegación permanente: el diseño se mantiene limpio y enfocado en la captura

**Comportamiento durante la edición de una nota:**
Una vez tomada la foto y abierto el panel de la nota, los íconos de acceso a otras secciones se ocultan para evitar toques accidentales y preservar el flujo. El usuario solo sale del panel mediante las acciones explícitas: Guardar, Nota nueva, Descartar, o cancelar (mecanismo exacto de cancelación a definir, ver "Detalles de UX pendientes").

Al tomar la foto, la misma pantalla evoluciona mostrando:
- La foto recién tomada
- **Herramientas de marcado** sobre la imagen (tres opciones):
  - **Subrayado tipo marcador** — para resaltar palabras u oraciones al estilo resumen
  - **Recuadro** — para enmarcar párrafos u oraciones extensas
  - **Dibujo libre / flechas** — para marcas específicas y anotaciones visuales
  - La última herramienta usada debe quedar seleccionada por defecto la próxima vez (persistencia de selección)
- Campo de texto para comentario (obligatorio para guardar)
- Campo opcional para número de página (manual, pero presentado de forma destacada para fomentar su ingreso — p.ej. primer campo del formulario o resaltado visualmente; detalle exacto se define al implementar)
- Selector de libro (incluye opción "+ Nuevo libro" al inicio de la lista)
- **Dos botones de acción:**
  - **Guardar** — guarda la nota y finaliza el flujo (vuelve a la cámara lista)
  - **Nota nueva** — guarda la nota actual e inmediatamente inicia el flujo de otra nota sobre la misma foto (imagen base limpia, sin marcas ni comentario)
- Botón "Descartar" (por si la foto salió mal)

### 2. Sección de libros (biblioteca)
Contenido:
- Lista de todos los libros registrados
- Botón "Agregar libro"
- Al tocar un libro: ver sus datos y las notas asociadas

### 3. Agregar / editar libro
Formulario con los campos que se definan (ver "Modelo de datos").

### 4. Sección de notas
Accesible tanto desde el menú principal (vista global) como al entrar a un libro específico (vista filtrada).

**Vista global (desde navegación principal):**
- Lista de todas las notas de todos los libros
- Filtro opcional por libro
- **Orden por defecto:** de más nueva a más vieja
- Control para invertir el orden (de más vieja a más nueva)

**Vista filtrada (desde un libro):**
- Solo las notas del libro seleccionado
- **Orden por defecto:** desde la primera a la última (según número de página; las notas sin página al final)
- Control para invertir el orden (de la última a la primera)

**Agrupación por página:**
En ambas vistas, las notas de la misma página del mismo libro se muestran agrupadas/contiguas (ya sea porque comparten foto o porque se tomaron varias fotos de la misma página). Esto permite ver todas las reflexiones sobre un mismo pasaje juntas.

En ambos casos, al tocar una nota se accede a verla en detalle y editarla.

### 5. Ver / editar nota
Contenido:
- Imagen con marcas
- Comentario (editable)
- Libro asociado (editable)
- Fecha de creación
- Botón "Guardar cambios"
- Botón "Eliminar"

---

## 💾 Modelo de datos

### Libro

| Campo | Tipo | Obligatorio | Notas |
|-------|------|-------------|-------|
| ID | identificador único | Sí | Generado automáticamente |
| Título | texto | Sí | |
| Autor | texto | No | |
| Fecha de inicio de lectura | fecha | No | |
| Fecha de finalización | fecha | No | |
| Portada (foto) | imagen | No | |
| Notas | opcional | No | Comentarios generales sobre el libro |

### Nota

| Campo | Tipo | Obligatorio | Notas |
|-------|------|-------------|-------|
| ID | identificador único | Sí | Generado automáticamente, sirve como índice |
| Imagen | foto de la página | Sí | |
| Imagen con marcas | foto con subrayados | No | Si el usuario marcó algo |
| Comentario | texto | Sí | No se permite guardar una nota sin comentario |
| Libro asociado | referencia a un libro | Sí | |
| Número de página | número | No | Ingreso manual |
| Fecha de creación | fecha y hora | Sí | Automática |
| Fecha de última edición | fecha y hora | Sí | Automática |

---

## ✅ Requisitos funcionales

1. Tomar fotos con la cámara del teléfono desde dentro de la app.
2. Escribir comentarios de texto asociados a una foto (obligatorio para guardar).
3. Marcar sobre la imagen con tres herramientas: subrayado, recuadro y dibujo libre.
4. Permitir varias notas sobre la misma foto (y varias fotos de la misma página).
5. Agrupar/indexar las notas de la misma página del mismo libro para mostrarlas juntas.
6. Crear, editar y eliminar libros.
7. Crear un libro desde la pantalla de captura, con detección de duplicados: al escribir el título se deben sugerir libros existentes con nombre similar para evitar entradas repetidas.
8. Crear, editar y eliminar notas.
9. Asociar cada nota a un libro.
10. Listar notas con un orden consistente y opciones para invertir el orden.
11. Listar libros.
12. Persistir los datos entre sesiones (que no se pierdan al cerrar la app).
13. Exportar los datos (libros y notas) a un archivo, para poder hacer respaldos.
14. Importar los datos desde un archivo de respaldo previamente exportado, por ejemplo al cambiar de teléfono.

---

## ⚙️ Requisitos no funcionales

1. **Rapidez:** el flujo de captura debe ser lo más corto posible.
2. **Funcionamiento offline:** la app debe funcionar sin conexión a internet.
3. **Almacenamiento local:** los datos se guardan en el propio teléfono, no en la nube.
4. **Privacidad:** las notas son personales, nadie más debe poder verlas.

---

## 🚫 Fuera del alcance del MVP

Funcionalidades interesantes pero que NO están en la primera versión:

- Búsqueda de notas por texto.
- OCR (reconocimiento del texto de la foto).
- Sincronización entre dispositivos / respaldo en la nube.
- Compartir notas.
- Exportar notas a PDF o texto.
- Etiquetas o categorías adicionales.
- Estadísticas de lectura.
- Integración con servicios como Goodreads.
- Importación automática de datos del libro desde internet al crearlo (título, autor, portada).
- Compartir notas o libros directamente a Reddit desde la app.
- Funcionalidad colaborativa: unirse a un grupo/proyecto donde los miembros publican notas visibles para el resto (requiere conexión a internet y cuenta de usuario).

Estas funcionalidades quedan registradas para considerarlas en versiones futuras.

---

## 🏷️ Ideas para nombre definitivo

> Lista viva de candidatos a nombre final de la app. Se debe verificar disponibilidad (búsqueda en Google Play Store, App Store, y búsqueda general de marcas/trademarks) antes de comprometerse con uno.

**Formato:** nombre — breve descripción del porqué — estado de verificación

### Candidatos

| Nombre | Racional | Disponibilidad verificada | Notas |
|--------|----------|---------------------------|-------|
| Marginalia | Término literario para notas al margen | ❌ No disponible | Ya existe "Marginalia: Book Quotes" en App Store con funcionalidad similar |
| Apostilla | Nota o comentario añadido a un texto (español) | ⚪ No verificado | Elegante y preciso, pero poco conocido |
| Subraya | Acción directa en español | ⚪ No verificado | Claro pero común |
| Marcapáginas | Familiar, evoca lectura | ⚪ No verificado | Un poco largo |
| Glosa | Comentario al margen (tradición medieval) | ⚪ No verificado | Corto y culto |
| Escolio | Nota explicativa al margen (tradición griega) | ⚪ No verificado | Muy culto, poco conocido |
| Notae | "Notas" en latín | ⚪ No verificado | Literario, sofisticado |
| Folio | Hoja de libro | ⚪ No verificado | Simple, relacionado directamente con libros |

### Criterios a considerar al elegir

- Corto y pronunciable en varios idiomas
- Disponible como dominio `.com` o `.app` (si se quiere sitio web)
- Sin conflicto con marcas registradas existentes
- Sin apps con ese nombre en Google Play y App Store
- Que transmita la esencia de la app (notas, libros, lectura)

### Cómo verificar disponibilidad (checklist)

Cuando queramos evaluar un nombre en serio, conviene revisar:
- [ ] Buscar en Google Play Store
- [ ] Buscar en Apple App Store
- [ ] Buscar el nombre en Google con y sin comillas
- [ ] Buscar en la base de marcas registradas del país correspondiente (en Argentina: INPI; en EE.UU.: USPTO; para internacional: WIPO)
- [ ] Verificar disponibilidad del dominio `.com` y `.app`
- [ ] Verificar disponibilidad del handle en redes sociales (Instagram, X, etc.) por si se quiere crear cuenta

---



### ✅ Resueltas

- ~~Datos del libro~~ → Título obligatorio; autor, fechas y portada opcionales. (Traer datos desde internet queda fuera del MVP.)
- ~~Número de página en la nota~~ → Manual y opcional, pero presentado de forma destacada.
- ~~Comentario obligatorio~~ → Sí, no se puede guardar una nota sin comentario.
- ~~Almacenamiento~~ → Local, sin nube.
- ~~Funcionamiento offline~~ → Confirmado.
- ~~Filtro por libro en sección de notas~~ → Confirmado.
- ~~Acceso a la sección de notas~~ → Ambas entradas: vista global desde el menú principal + vista filtrada desde cada libro.
- ~~Nombre de la app~~ → "Marginalia" como nombre provisional de desarrollo. Nombre definitivo se elige antes de publicar (ver sección "Ideas para nombre definitivo").
- ~~Herramienta de marcado~~ → Tres herramientas: subrayado, recuadro y dibujo libre. La última usada queda seleccionada por defecto. Implementación incremental (primero subrayado, luego recuadro, luego dibujo libre).
- ~~Orden de las notas~~ → Por defecto: más nuevas primero (vista global) y de primera a última página (dentro de un libro). Con control para invertir el orden.
- ~~Varias notas por foto / foto repetida~~ → Sí, ambas permitidas. Implementado mediante botones "Guardar" y "Nota nueva". Notas de la misma página se agrupan visualmente.
- ~~Creación de libro desde captura~~ → Sí, con detección de títulos similares para evitar duplicados.
- ~~Formato de backup~~ → JSON (decisión preliminar, revisable en el futuro si el tamaño se vuelve problema).
- ~~Navegación entre secciones~~ → Enfoque minimalista: cámara como pantalla principal + dos íconos en esquina para acceder a Libros y Notas. Durante la edición de una nota, los íconos se ocultan.

### 🟡 Detalles de UX pendientes (para refinar durante el diseño visual e implementación)

Estos son detalles finos que no bloquean el diseño general pero que conviene resolver antes o durante la Fase 3:

1. **Cómo destacar visualmente el campo de número de página** para fomentar su ingreso sin hacerlo obligatorio (opciones: ponerlo primero, resaltarlo, texto placeholder sugerente, un recordatorio si se deja vacío, etc.).
2. **Mecanismo de cancelación del panel de nota.** Opciones consideradas: un ícono de X visible en el panel, tap fuera del panel, gesto de deslizar hacia abajo, botón "Descartar" explícito. Descartado: tap fuera del panel (riesgo de cancelación accidental).
3. **Posición exacta y diseño de los dos íconos de navegación** (Libros y Notas) en la pantalla principal.
4. **Diseño y íconos específicos** para las herramientas de marcado y el selector de herramienta.

---

## 🗺️ Diagrama de flujo (versión en palabras)

```
[ABRIR APP]
     ↓
[CÁMARA LISTA EN PANTALLA PRINCIPAL]
     ↓
[TOMAR FOTO] ──→ [DESCARTAR] ──→ (volver a cámara)
     ↓
[APARECE: foto + campo comentario + selector libro + herramientas de marcado]
     ↓
[MARCAR (opcional)] + [ESCRIBIR COMENTARIO] + [SELECCIONAR LIBRO]
     ↓
[GUARDAR]
     ↓
[VOLVER A CÁMARA LISTA]

Desde la pantalla principal también se puede ir a:
  → Sección LIBROS (ver, agregar, editar)
  → Sección NOTAS (ver, editar, eliminar)
```

---

## 📝 Próximos pasos

1. Revisar este documento juntos.
2. Resolver las preguntas abiertas.
3. Ajustar lo necesario.
4. Cerrar la Fase 1 y pasar a la Fase 2 (preparación del entorno).
