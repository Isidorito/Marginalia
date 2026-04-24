# Tecnologías Rechazadas

> Registro de herramientas, comandos y enfoques descartados para este proyecto, con la justificación correspondiente. Este documento es parte del análisis que se espera del ejercicio: entender qué no se puede usar en un entorno corporativo y por qué.

**Fecha:** 23 de abril de 2026
**Estado:** 🟡 Documento vivo — se actualiza cuando aparecen nuevas herramientas descartadas.

---

## 📝 Historial de cambios

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 1.0 | 23/04/2026 | Creación inicial del documento. Categorías: descartadas por incidente real (ngrok), descartadas preventivamente (emuladores Android, Docker, paquetes con binarios postinstall), enfoques descartados por diseño (app web, nube, máquina personal), herramientas bajo revisión (Expo sin tunnel, Android Studio). Incluye reflexión final conectando con el ejercicio laboral. |
| 1.1 | 24/04/2026 | Limpieza de referencias al nombre de la empresa, reemplazadas por "corporativo / empresarial" genérico. |
| 1.2 | 24/04/2026 | Sanitización de descripciones específicas sobre los mecanismos de remediación del incidente de ngrok. |

---

## 🛡️ Filosofía de esta lista

Una herramienta termina en esta lista por alguna de las siguientes razones:

1. **Generó un incidente real** en este proyecto (ngrok es el ejemplo).
2. **Pertenece a una categoría** conocida por disparar alertas en sistemas de seguridad corporativa (tunneling, proxies reversos, remote access).
3. **Expone superficies de ataque** que razonablemente activarían monitoreo (binarios descargados en tiempo de ejecución, conexiones persistentes a servidores externos).
4. **Fue desestimada conceptualmente** desde el diseño (p.ej. aplicaciones web, cuando el desafío pide específicamente una app móvil).

**Regla general:** ante la duda, se descarta. El costo de un falso positivo de seguridad (remediación, tiempo perdido, seguimiento con IT) es desproporcionado comparado con la conveniencia que aporta una herramienta específica.

---

## ❌ Herramientas descartadas por incidente real

### ngrok (y toda herramienta de tunneling reverso)

**Qué es:** ngrok es una herramienta que crea un túnel seguro desde un servidor remoto hasta tu máquina local, exponiendo un puerto local al internet público a través de servidores de ngrok.com. Otras herramientas equivalentes: `localtunnel`, `serveo`, `pinggy`, `bore`, `frp`, Cloudflare Tunnel.

**Para qué se suele usar legítimamente:** desarrolladores que quieren mostrar una app en desarrollo a alguien fuera de su red local, webhooks en desarrollo, pruebas de integraciones.

**Por qué está descartada:** Las herramientas de tunneling reverso están **en la lista negra de facto** de prácticamente todos los sistemas de seguridad corporativa (Microsoft Defender for Endpoint, CrowdStrike, SentinelOne, Carbon Black) porque también son una de las formas más comunes que usan los atacantes para establecer comunicación persistente con máquinas comprometidas (command & control). Desde el punto de vista del antivirus, es muy difícil distinguir entre un desarrollador usando ngrok legítimamente y un malware usando ngrok para comunicarse con su operador.

**Incidente concreto en este proyecto:** El 23/04/2026, durante el troubleshooting de conexión PC↔teléfono con Expo, se ejecutó `npx expo start --tunnel`. Esto desencadenó la descarga automática de `@expo/ngrok`. Los sistemas de seguridad detectaron la descarga y activaron controles automatizados. La remediación requirió aproximadamente un día de trabajo.

**Consecuencia práctica:** **Nunca** usar las flags `--tunnel` o similares en Expo ni en ninguna otra herramienta. Nunca instalar ngrok, localtunnel, ni equivalentes como paquetes. Si se necesita que el teléfono vea la PC, usar exclusivamente la red Wi-Fi local configurada apropiadamente (firewall + red clasificada como Privada).

---

## ❌ Herramientas descartadas preventivamente

### Emuladores de Android vía descarga automática de imágenes

**Qué es:** Android Studio y herramientas asociadas (AVD Manager, sdkmanager) descargan imágenes de sistemas Android precompilados (varios GB) desde servidores de Google al configurar un emulador.

**Por qué cautela:** La descarga automática de binarios ejecutables grandes desde servidores externos puede generar alertas. Además, los emuladores de Android crean adaptadores de red virtuales y procesos persistentes que suelen ser escrutados por herramientas EDR.

**Estado:** No está descartada absolutamente, pero requiere evaluación específica antes de instalarla. Si se evalúa Android Studio como alternativa a Expo, el paso de configurar emulador necesita revisión particular.

### Docker Desktop / contenedores locales

**Qué es:** Docker permite correr contenedores aislados con software encapsulado.

**Por qué cautela:** Docker Desktop en Windows usa virtualización (WSL2 o Hyper-V) que modifica configuraciones del sistema a nivel bajo y activa servicios persistentes. En entornos corporativos muchas veces requiere aprobación específica.

**Estado:** Innecesario para este proyecto, pero queda documentado por si aparece la tentación de usarlo.

### Paquetes npm con binarios precompilados descargados en postinstall

**Qué es:** Algunos paquetes npm, al instalarse, descargan binarios específicos de la plataforma desde URLs arbitrarias usando scripts `postinstall`. Ejemplos históricos problemáticos: `node-sass` (antes), `puppeteer` (descarga Chrome), `electron` (descarga runtime de Electron).

**Por qué cautela:** La descarga de binarios arbitrarios durante `npm install` es difícil de monitorear y puede activar antivirus. Aunque legítimos en su mayoría, son vectores comunes de supply chain attacks.

**Estado:** No es un descarte absoluto, pero **cada dependencia nueva que se incorpore al proyecto debe revisarse** para ver si tiene scripts postinstall que descarguen binarios. Preferir alternativas que no descarguen nada externo al ecosistema npm puro.

---

## ❌ Enfoques descartados por diseño

### Aplicación Web (PWA o web tradicional)

**Qué es:** Desarrollar la funcionalidad como una página web en lugar de una app Android.

**Por qué se descartó:** El desafío planteado requiere específicamente una app móvil. Además, desarrollar una app con esta funcionalidad como web tradicional es considerablemente más simple y resta valor al ejercicio de analizar las dificultades del vibecoding para desarrollo móvil.

**Nota:** Esta decisión fue tomada antes del incidente de ngrok. A pesar de que una app web habría evitado el incidente, el desafío sigue siendo hacer una app móvil.

### Almacenamiento en la nube para datos del usuario

**Qué es:** Guardar notas y libros en un backend remoto (Firebase, Supabase, etc.).

**Por qué se descartó:** En Fase 1 se decidió que el MVP usa solo almacenamiento local del teléfono. Usar servicios en la nube añadiría complejidad de autenticación, costos potenciales, dependencias de terceros, y un posible nuevo frente de revisión de seguridad corporativa.

### Desarrollo en computadora personal

**Qué es:** Usar una máquina personal fuera del alcance corporativo para evitar todas las restricciones.

**Por qué se descartó:** El requerimiento del ejercicio es que el proyecto se desarrolle en equipamiento corporativo, ya que parte del valor está en documentar las fricciones con el entorno empresarial real.

---

## ⚠️ Herramientas bajo revisión (aún no decididas)

Estas son herramientas cuya inclusión aún no está resuelta y se están evaluando:

### Expo sin tunnel

**Estado:** Pendiente de decisión.

**Análisis a favor:** Expo sin la flag `--tunnel` solo abre un servidor HTTP local en el puerto 8081. No descarga binarios externos en tiempo de ejecución más allá de los paquetes npm normales del proyecto. Es técnicamente equivalente a un servidor de desarrollo web local estándar.

**Análisis en contra:** Aunque técnicamente más seguro que la modalidad tunnel, no hay garantía del 100% de que no active alertas corporativas. Los sistemas EDR modernos son heurísticos y pueden marcar comportamientos sin razón aparente.

### Android Studio + Emulador nativo

**Estado:** Pendiente de decisión como alternativa a Expo.

**Análisis a favor:** Herramienta oficial de Google, ampliamente usada en empresas. No requiere comunicación PC↔teléfono físico si se usa el emulador. Menos "magia" que Expo.

**Análisis en contra:** Pesada (varios GB de instalación). Los emuladores descargan imágenes de sistema que son binarios ejecutables grandes. Curva de aprendizaje más pronunciada. La experiencia de vibecoding es menos ágil (cada cambio requiere compilar).

---

## 📌 Política para agregar herramientas a esta lista

Si en algún momento surge una herramienta candidata para el proyecto que:

- Pertenece a una categoría de riesgo conocida (tunneling, remote access, VPN, crypto mining, binarios externos)
- Fue observada generando alertas en la máquina
- Tiene documentación de activar antivirus corporativos

Se documenta acá con su justificación antes de descartarla formalmente.

---

## 💡 Reflexión — Lo que este documento revela del ejercicio

Esta lista en sí misma es un entregable valioso del ejercicio. Documenta:

1. **La brecha entre lo que es técnicamente posible y lo que es corporativamente viable.** Mucha documentación de desarrollo moderna asume entornos sin restricciones.
2. **El costo real de no validar antes de ejecutar** (un día perdido por un comando aparentemente inocuo).
3. **Una de las principales fricciones del vibecoding:** las sugerencias de la IA tienden a ser "técnicamente correctas para un desarrollador promedio", no necesariamente "seguras para este entorno específico". El usuario debe aplicar filtros que la IA por defecto no aplica.
