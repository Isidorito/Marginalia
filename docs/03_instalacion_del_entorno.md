# Instalación del Entorno de Desarrollo

**Fecha:** 22 de abril de 2026
**Fase:** 2 — Preparación del entorno
**Estado:** ✅ Completada

---

## 📝 Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 22/04/2026 | Creación inicial con los 8 pasos de instalación, consideraciones corporativas, troubleshooting básico y checklist. |
| 1.1 | 22/04/2026 | Ajustada ubicación del proyecto de prueba a `C:\dev\` (fuera de OneDrive). |
| 1.2 | 22/04/2026 | Troubleshooting ampliado significativamente con problemas reales encontrados: spawn UNKNOWN por OneDrive, Expo con 127.0.0.1, red clasificada como Pública, restricciones de Xiaomi. Agregada sección de comandos útiles. Checklist marcado como completo. |
| 1.3 | 24/04/2026 | Limpieza de referencias al nombre de la empresa, reemplazadas por "entorno corporativo" genérico. |
| 1.4 | 24/04/2026 | Agregados warnings explícitos sobre el uso de `npx expo start --tunnel`. Eliminada la sugerencia activa de usar tunnel como solución a aislamiento de red. |

**Nota:** Este documento refleja el entorno inicial basado en Expo. Tras el incidente de ngrok del 23/04/2026, parte del entorno fue desinstalado. Las decisiones sobre el nuevo stack pueden requerir un nuevo documento o una revisión mayor de este.

---

## 📋 Resumen de lo que vamos a instalar

Este documento detalla, paso a paso, cómo dejar la computadora lista para desarrollar la app. Cada paso incluye: qué se instala, por qué, cómo se instala, y cómo verificar que quedó bien.

| # | Herramienta | ¿Para qué sirve? | ¿Requiere cuenta? |
|---|-------------|------------------|--------------------|
| 1 | **Node.js 22 LTS** | Motor que ejecuta JavaScript fuera del navegador. Sin Node, nada funciona. | No |
| 2 | **Git** ✅ | Control de versiones (guardar historial del código). Ya instalado. | No |
| 3 | **Visual Studio Code** | Editor de código donde vamos a escribir todo. | No |
| 4 | **Extensiones de VS Code** | Herramientas dentro del editor (formateo, autocompletado, etc.). | No |
| 5 | **Cuenta en GitHub** | Respaldar el código en la nube y tener historial online. | Sí |
| 6 | **Cuenta en Expo** | Servicio que facilita el desarrollo y pruebas de la app. | Sí |
| 7 | **Expo Go (teléfono)** | App en tu Android para ver tu app en desarrollo. | No |
| 8 | **Proyecto de prueba** | Verificación final de que todo funciona junto. | — |

**Tiempo estimado:** 1.5 a 3 horas, dependiendo de la velocidad de internet y si aparecen obstáculos corporativos.

⚠️ **Podés hacer esto en múltiples sesiones.** No hace falta completar todo de una vez. Cada paso es independiente hasta el paso 8.

---

## ⚠️ Consideraciones para entorno corporativo

Antes de empezar, algunas cosas para tener en cuenta:

**Software aprobado.** Validar con la política de seguridad de la empresa cuáles de estas herramientas están en la lista blanca. Node.js, Git, VS Code y las extensiones estándar suelen estar permitidos pero cada empresa define sus propias reglas.

**Proxy de red.** Si la red corporativa usa proxy, `npm` (el gestor de paquetes de Node) puede fallar al descargar librerías. Si pasa, hay comandos específicos para configurar el proxy — los dejamos anotados si aparece el problema.

**Antivirus / Windows Defender corporativo.** A veces marcan como sospechosos algunos archivos descargados de `npm`. Si eso pasa, avisar a IT.

**Permisos de carpeta.** Si instalamos herramientas en ubicaciones personalizadas, algunas carpetas corporativas pueden estar restringidas.

---

## 🔧 Paso 1 — Instalar Node.js 22 LTS

### ¿Qué es y para qué?

Node.js es el motor que ejecuta código JavaScript fuera del navegador. Aunque estemos haciendo una app móvil, todas las herramientas de desarrollo de React Native corren sobre Node: el servidor de desarrollo, el empaquetador, los tests, etc. **Sin Node, nada funciona.**

La versión LTS ("Long Term Support") es la estable, recomendada para uso real. La 22 es la LTS actual.

### Instalación

1. Abrir el navegador e ir a **https://nodejs.org/**
2. Descargar el instalador **"LTS"** para Windows (archivo `.msi`, 64-bit).
3. Ejecutar el instalador.
4. Aceptar los valores por defecto en todas las pantallas. En particular:
   - Dejar marcada la opción de añadir Node al PATH (viene marcada por defecto).
   - Se puede desmarcar la opción de herramientas opcionales de compilación nativas (Chocolatey, Python) — **NO las vamos a necesitar** y evitan instalaciones adicionales.
5. Terminar la instalación.

### Verificación

Abrir **PowerShell** (Windows + X → Terminal o PowerShell) y ejecutar:

```powershell
node --version
npm --version
```

Debería mostrar algo como:
```
v22.xx.x
10.x.x
```

✅ Si aparecen los números de versión, Node está instalado correctamente.
❌ Si dice "command not found" o similar, reiniciar PowerShell o la computadora y volver a probar.

### Datos a registrar

Al terminar este paso, actualizar en `01_plan_del_proyecto.md` la tabla "Entorno de desarrollo":
- Node.js: versión instalada y fecha.

---

## 🔧 Paso 2 — Verificar y configurar Git

### ¿Qué es y para qué?

Git es el sistema de control de versiones más usado del mundo. Guarda el historial de cambios de tu código y te permite volver a versiones anteriores si algo sale mal. También es la base para subir el código a GitHub.

Ya lo tenés instalado, solo hay que verificar la versión y configurar tu identidad (nombre + email) para que cada cambio quede asociado a vos.

### Verificación de la instalación

En PowerShell:

```powershell
git --version
```

Debería mostrar algo como `git version 2.xx.x.windows.x`.

### Configurar identidad

Ejecutar estos dos comandos **reemplazando con tus datos reales**:

```powershell
git config --global user.name "Tu Nombre Completo"
git config --global user.email "tu_email@ejemplo.com"
```

> 💡 **Importante sobre el email:** el email que uses acá debería coincidir con el email de tu cuenta de GitHub (que vamos a crear en el paso 5). Si usás una cuenta personal de GitHub, usá tu email personal acá. Si usás una corporativa, usá el corporativo.

### Verificar la configuración

```powershell
git config --global user.name
git config --global user.email
```

Deberían mostrar los valores que configuraste.

### Datos a registrar

- Git: versión instalada y fecha.

---

## 🔧 Paso 3 — Instalar Visual Studio Code

### ¿Qué es y para qué?

VS Code es un editor de código. Es gratis, de código abierto, y es el editor más usado por desarrolladores actualmente. Lo vamos a usar para escribir todo el código de la app.

### Instalación

1. Ir a **https://code.visualstudio.com/**
2. Descargar el instalador para Windows (User Installer, 64-bit).
3. Ejecutar el instalador.
4. Durante la instalación, **marcar estas opciones** (algunas no vienen marcadas por defecto):
   - ✅ Agregar la acción "Open with Code" al menú contextual de archivos
   - ✅ Agregar la acción "Open with Code" al menú contextual de carpetas
   - ✅ Registrar Code como editor para tipos de archivo compatibles
   - ✅ Agregar al PATH (viene marcado)
5. Terminar la instalación.

### Verificación

Abrir VS Code (desde el menú de inicio o escribiendo `code` en PowerShell).

Si se abre la aplicación, está instalado correctamente.

### Datos a registrar

- Visual Studio Code: versión instalada y fecha. (La versión aparece en Ayuda → Acerca de.)

---

## 🔧 Paso 4 — Instalar extensiones esenciales de VS Code

### ¿Qué son y para qué?

Las extensiones añaden capacidades al editor. Para desarrollar una app React Native, conviene tener algunas que ayudan con el formateo, detección de errores y autocompletado.

### Extensiones a instalar

Abrir VS Code → ir al ícono de extensiones en la barra lateral izquierda (o `Ctrl+Shift+X`) → buscar e instalar cada una:

1. **ES7+ React/Redux/React-Native snippets** (por *dsznajder*)
   Snippets útiles para escribir componentes React Native más rápido.

2. **Prettier - Code formatter** (por *Prettier*)
   Formatea el código automáticamente siguiendo convenciones estándar.

3. **ESLint** (por *Microsoft*)
   Detecta errores y problemas en el código antes de ejecutarlo.

4. **React Native Tools** (por *Microsoft*)
   Herramientas específicas para trabajar con React Native.

5. **GitLens — Git supercharged** (por *GitKraken*)
   Muestra información de Git directamente en el editor (quién cambió qué, cuándo).

6. **Error Lens** (por *Alexander*)
   Muestra los errores y advertencias directamente junto a la línea afectada.

7. **Auto Rename Tag** (por *Jun Han*)
   Al renombrar una etiqueta HTML/JSX, renombra la de cierre automáticamente.

8. **Spanish Language Pack for Visual Studio Code** (por *Microsoft*)  *(opcional)*
   Traduce la interfaz de VS Code al español. Solo si lo preferís así.

### Verificación

En el panel de extensiones, las instaladas aparecen bajo "INSTALLED".

---

## 🔧 Paso 5 — Crear cuenta en GitHub

### ¿Qué es y para qué?

GitHub es el servicio más popular para hostear código online. Ahí subimos el código de la app para:
- Tener un respaldo en la nube (si la laptop muere, el código está a salvo).
- Ver el historial completo de cambios visualmente.
- (En el futuro) Colaborar con otras personas.

### Creación de cuenta

1. Ir a **https://github.com/**
2. Click en "Sign up".
3. Usar el mismo email que configuraste en Git (paso 2).
4. Elegir un nombre de usuario — **ojo**: este nombre va a ser público y aparecer en las URLs de tus proyectos. Mejor elegir algo neutro, no bromas ni cosas muy temporales.
5. Confirmar el email con el enlace que te llega.
6. Completar el onboarding (pueden pedir preferencias, se puede saltar).

### Configurar autenticación

GitHub requiere autenticación para subir código desde tu computadora. La forma moderna es mediante un **Personal Access Token** o configurando **Git Credential Manager** (viene con Git para Windows).

La buena noticia: Git Credential Manager probablemente ya está configurado y la primera vez que hagas `git push`, te va a pedir autenticarte en el navegador. Lo hacemos cuando llegue el momento, no ahora.

### Datos a registrar

En `01_plan_del_proyecto.md`, en la tabla de cuentas:
- GitHub: usuario elegido y email usado.

---

## 🔧 Paso 6 — Crear cuenta en Expo

### ¿Qué es y para qué?

Expo es una plataforma que simplifica el desarrollo de apps con React Native. Con una cuenta de Expo podemos:
- Usar la app "Expo Go" en el teléfono para ver la app en desarrollo.
- Acceder a herramientas de build y publicación.
- Compartir la app en desarrollo con otros (opcional).

Es **gratis para el uso que le vamos a dar**.

### Creación de cuenta

1. Ir a **https://expo.dev/signup**
2. Crear cuenta con email (puede ser el mismo de GitHub).
3. Elegir un nombre de usuario.
4. Confirmar email.

### Datos a registrar

- Expo: usuario elegido y email usado.

---

## 🔧 Paso 7 — Instalar Expo Go en el teléfono Android

### ¿Qué es y para qué?

Expo Go es una aplicación para Android que permite ejecutar tu app en desarrollo directamente en tu teléfono sin tener que compilarla e instalarla cada vez. Escaneas un código QR desde la computadora y tu app aparece en el teléfono. Cada cambio en el código se refleja casi al instante.

### Instalación

1. Abrir **Google Play Store** en el teléfono.
2. Buscar **"Expo Go"**.
3. Instalar.
4. Abrir la app.
5. Iniciar sesión con la cuenta de Expo creada en el paso 6.

### Verificación

Si la app abre y muestra tu usuario logueado, está listo.

### Datos a registrar

Anotar en `01_plan_del_proyecto.md` los datos del teléfono:
- Modelo del teléfono Android.
- Versión de Android (15).
- App Expo Go instalada: ✅.

---

## 🔧 Paso 8 — Proyecto de prueba (verificación final)

### ¿Qué y para qué?

Antes de empezar a desarrollar Marginalia en serio, vamos a crear un **proyecto de prueba** (un "Hola Mundo") para verificar que todas las piezas se comunican bien: Node → Expo CLI → computadora → teléfono vía Expo Go.

Si algo falla, preferimos descubrirlo ahora con un proyecto descartable antes que más adelante con el proyecto real.

### Crear el proyecto

⚠️ **Importante sobre la ubicación: NO usar carpetas sincronizadas por OneDrive, Google Drive o similar.** Las herramientas de desarrollo generan decenas de miles de archivos (la carpeta `node_modules`) que los servicios de sincronización intentan subir en tiempo real, lo que puede: saturar la conexión, bloquear archivos mientras se compilan, corromper builds, y causar errores extraños tipo `spawn UNKNOWN`.

**Ubicación recomendada:** `C:\dev\` como carpeta raíz para todos los proyectos de desarrollo.

1. Abrir PowerShell.
2. Crear la carpeta `dev` si no existe:

   ```powershell
   mkdir C:\dev
   ```

3. Navegar a la carpeta:

   ```powershell
   cd C:\dev
   ```

4. Crear el proyecto de prueba:

   ```powershell
   npx create-expo-app@latest hola-mundo
   ```

   Esto puede tardar varios minutos — descarga muchas dependencias. Si la red corporativa tiene proxy, puede fallar (ver sección de troubleshooting).

4. Entrar al proyecto:

   ```powershell
   cd hola-mundo
   ```

5. Iniciar el servidor de desarrollo:

   ```powershell
   npx expo start
   ```

6. Aparece un **código QR** en la terminal, junto con un menú de opciones.

### Probar en el teléfono

1. Abrir **Expo Go** en el teléfono.
2. Usar la opción "Scan QR code" para escanear el código que aparece en la computadora.
3. **Importante:** el teléfono y la computadora deben estar en la **misma red Wi-Fi** para que se puedan comunicar.
4. La app debería cargar en el teléfono en unos segundos.

### Verificación

✅ Si ves la pantalla de bienvenida de Expo en tu teléfono, **todo el entorno está funcionando**.

❌ Si falla, ir a la sección de troubleshooting al final del documento.

### Datos a registrar

En `01_plan_del_proyecto.md`:
- Expo CLI: versión instalada (`npx expo --version`) y fecha.
- Fase 2: marcar tareas como completadas.

---

## 🧰 Troubleshooting — Problemas frecuentes

> Esta sección crece con cada problema nuevo que encontramos. Si aparece un error no listado, vale la pena investigar y dejarlo documentado.

### Cómo diagnosticar problemas de conexión PC ↔ Teléfono

La conexión entre el servidor de Expo (PC) y Expo Go (teléfono) es la fuente más común de problemas. Antes de aplicar soluciones, conviene diagnosticar **dónde** está fallando exactamente. Recomendado hacerlo en este orden:

**1. Verificar que ambos dispositivos están en la misma red Wi-Fi.**
Si la PC está en cable de red y el teléfono en Wi-Fi, asegurarse de que ambos pertenecen a la misma red local.

**2. Obtener la IP de la PC.**
En PowerShell ejecutar `ipconfig` y buscar la IPv4 del adaptador Wi-Fi (o del adaptador activo). Debería tener formato `192.168.X.X` o `10.X.X.X`.

**3. Verificar que Expo muestra la IP correcta.**
Al ejecutar `npx expo start`, la línea "Metro waiting on exp://..." debe mostrar la IP de la PC, **no** `127.0.0.1`. Si muestra localhost, ver la sección correspondiente abajo.

**4. Probar conexión desde el navegador del teléfono.**
Abrir el navegador del celular y visitar `http://[IP-de-la-PC]:8081`. Si carga algo (aunque sea una página rara), la red funciona. Si da timeout, hay un bloqueo entre los dispositivos — seguir investigando.

**5. Ping desde el teléfono a la PC.**
Con una app tipo "Network Analyzer" o "Ping" desde el Play Store, hacer ping a la IP de la PC. Si el ping responde pero el navegador no carga el puerto 8081, el problema es específico de TCP (firewall, no red).

---

### Problema: "npx" o "npm" no reconocido como comando

Node.js no quedó correctamente en el PATH del sistema.

**Solución:** Cerrar todas las ventanas de PowerShell, reiniciar la computadora, y volver a probar. Si persiste, reinstalar Node.js.

---

### Problema: Error de red al hacer `npx create-expo-app` o `npm install`

Típicamente ocurre en redes corporativas con proxy.

**Solución:** Configurar el proxy en npm:
```powershell
npm config set proxy http://PROXY:PUERTO
npm config set https-proxy http://PROXY:PUERTO
```
Los valores exactos del proxy hay que pedirlos al equipo de IT de la empresa.

---

### Problema: `spawn UNKNOWN` al ejecutar `npx expo start --tunnel`

> ⚠️ **Este troubleshooting se mantiene como referencia histórica, pero `--tunnel` NO debe usarse en entornos corporativos.** El modo tunnel descarga `ngrok` (herramienta de tunneling reverso) y puede disparar controles de seguridad con consecuencias graves. Ver `04_tecnologias_rechazadas.md`.

Error que ocurre cuando Node intenta ejecutar el binario de ngrok pero algo lo interfiere silenciosamente al lanzarse.

**Causa más común:** El proyecto está dentro de una carpeta sincronizada por **OneDrive** (o Google Drive, Dropbox, etc.). Estos servicios "agarran" archivos en tiempo real para subirlos, y si lo hacen justo cuando Node intenta ejecutarlos, el proceso falla.

**Solución:** Mover el proyecto a una carpeta fuera de cualquier servicio de sincronización. Por ejemplo:
```powershell
# Detener Expo si está corriendo (Ctrl+C)
mkdir C:\dev
Move-Item -Path "[ruta-actual-del-proyecto]" -Destination "C:\dev\[nombre-proyecto]"
cd C:\dev\[nombre-proyecto]
```

**Causa secundaria posible:** Antivirus corporativo agresivo (tipo CrowdStrike, SentinelOne, Symantec) bloqueando el ejecutable. Solicitar a IT una excepción para la carpeta del proyecto.

---

### Problema: Expo muestra "Metro waiting on exp://127.0.0.1:8081" en lugar de la IP real

Cuando Expo no detecta bien la red local, usa `127.0.0.1` (localhost) como fallback. El problema: localhost apunta a "la propia máquina", entonces cuando el teléfono escanea el QR e intenta conectarse, busca un servidor dentro de sí mismo en lugar de en la PC.

**Solución:** Forzar la IP correcta manualmente mediante una variable de entorno.

En PowerShell, antes de iniciar Expo:
```powershell
$env:REACT_NATIVE_PACKAGER_HOSTNAME="[IP-de-la-PC]"
npx expo start --clear
```

Reemplazar `[IP-de-la-PC]` por la IPv4 obtenida con `ipconfig`.

⚠️ **Limitación:** la variable solo dura mientras esa ventana de PowerShell esté abierta. Si se cierra la ventana, hay que volver a definirla. Para hacerlo permanente, se puede agregar al perfil de PowerShell (tema aparte, consultar si es necesario).

---

### Problema: El teléfono no se conecta al servidor Expo (error "Failed to download remote update")

Este error genérico puede tener varias causas. Descartarlas en orden:

**Causa 1 — La red Wi-Fi está clasificada como "Pública" en Windows.** 
Windows aplica reglas de firewall más estrictas en redes públicas. Una regla de firewall puede estar permitiendo el puerto 8081 "solo para redes privadas" y por eso no funciona.

Verificar con:
```powershell
Get-NetConnectionProfile
```
Buscar el campo `NetworkCategory`. Si dice `Public`, cambiarla a `Private`:
```powershell
Set-NetConnectionProfile -Name "[NombreDeTuRed]" -NetworkCategory Private
```

**Causa 2 — Windows Firewall bloquea el puerto 8081.**
Agregar regla de firewall (PowerShell como administrador):
```powershell
New-NetFirewallRule -DisplayName "Expo Metro Bundler" -Direction Inbound -LocalPort 8081 -Protocol TCP -Action Allow -Profile Private
```

**Causa 3 — Aislamiento de red ("Client Isolation") en la Wi-Fi.**
Algunas redes (especialmente corporativas o Wi-Fi públicas) impiden que los dispositivos se vean entre sí. Síntoma: hasta el ping falla.
**Solución:** usar el hotspot personal del teléfono con la computadora conectada a él.

> ⚠️ **NO usar `npx expo start --tunnel` como alternativa.** El modo tunnel de Expo descarga automáticamente `ngrok` (una herramienta de tunneling reverso) que dispara alertas de seguridad en entornos corporativos y puede generar consecuencias graves (un incidente real en este proyecto resultó en aproximadamente un día de trabajo perdido). Ver `04_tecnologias_rechazadas.md` para el detalle completo.

**Causa 4 — Restricciones del teléfono (común en Xiaomi/MIUI, Huawei, OnePlus).**
Estos fabricantes tienen sistemas agresivos de ahorro de energía que pueden bloquear conexiones de red de apps aunque estén en primer plano.

En teléfonos Xiaomi específicamente:
- **Ajustes → Aplicaciones → Administrar aplicaciones → Expo Go**
- Activar **Inicio automático** (Autostart)
- **Ahorro de batería** → "Sin restricciones"
- Verificar permisos: Cámara, Almacenamiento, y **"Dispositivos cercanos"** / **"Red local"** si aparece
- **Datos de red** → habilitar Wi-Fi
- (Opcional avanzado) Desactivar "MIUI Optimization" en Opciones de desarrollador

---

### Problema: El QR del proyecto falla con "Unable to resolve module ./index"

Este error suele aparecer al probar manualmente URLs como `http://localhost:8081/index.bundle` en proyectos que usan **Expo Router** (el sistema moderno).

**Causa:** Expo Router no usa un archivo `index.js` en la raíz, sino que organiza las pantallas en la carpeta `app/`. La URL `/index.bundle` no aplica a estos proyectos.

**Solución:** No es un error real del proyecto — solo significa que esa URL específica no corresponde. Si el QR de `npx expo start` funciona desde Expo Go, el proyecto está bien.

---

### Problema: Windows Defender o antivirus bloquean archivos de npm

Algunos paquetes de npm activan falsos positivos en antivirus agresivos (especialmente en equipos corporativos).

**Solución:** Pedir a IT una excepción para la carpeta donde viven los proyectos (por ejemplo `C:\dev\`).

---

### 💡 Comandos útiles de referencia

Para diagnóstico rápido:

```powershell
# Ver versión de Node, npm, Git
node --version
npm --version
git --version

# Ver IP de la PC
ipconfig

# Ver adaptadores de red activos y perfil
Get-NetConnectionProfile

# Ver reglas de firewall relacionadas a Expo
Get-NetFirewallRule -DisplayName "*Expo*"

# Ver servicios de seguridad corriendo
Get-MpComputerStatus
Get-Service | Where-Object {$_.Status -eq "Running"}

# Limpiar caché de Expo al iniciar
npx expo start --clear

# Forzar hostname
$env:REACT_NATIVE_PACKAGER_HOSTNAME="[IP]"
npx expo start
```

---

## ✅ Checklist final de la Fase 2

- [x] Node.js instalado y verificado (`node --version`)
- [x] Git configurado con nombre y email
- [x] Visual Studio Code instalado
- [x] Extensiones esenciales instaladas en VS Code
- [x] Cuenta de GitHub creada y email confirmado
- [x] Cuenta de Expo creada y email confirmado
- [x] Expo Go instalado en el teléfono Android y sesión iniciada
- [x] Proyecto `hola-mundo` creado y corriendo en el teléfono
- [x] `01_plan_del_proyecto.md` actualizado con versiones y cuentas

**🎉 Fase 2 completada exitosamente.** Pasamos a la **Fase 3: Primera versión funcional (MVP)**.
