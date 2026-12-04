# Changelog (Últimos 10 releases)

## v2.4.0 (versionCode 54)
- **Video y Audio independientes (Solo Video / Solo Audio / Ambos):**
  - Nuevos switches `Habilitar Video` y `Habilitar Audio` en Web, Android y JSON remoto (`videoEnabled`, `audioEnabled`).
  - En modo **Solo Audio**, usa `NoVideoSource` + `setOnlyAudio(true)` (no abre la cámara física ni envía video por SRT). En modo **Solo Video**, usa `NoAudioSource` + `setOnlyVideo(true)` (no abre el micrófono).
- **Configuración en 4 pestañas limpias (`SRT` | `Video` | `Audio` | `Sistema`):**
  - `ABR` pasa a la pestaña `SRT` junto a los parámetros generales de transmisión.
  - `Audio` suma calidad `AAC 64k / 96k / 128k / 192k` y selector de fuente de micrófono Android (`Default`, `Camcorder`, `Voz`, `Sin procesar`).
  - Diseño compacto sin scroll en Web (`fitModal()`) y rediseño limpio en Android (`dialog_settings.xml`, con selector `Perfil auto-conectar` en `Sistema`).
- **Nuevo panel en vivo `Audio / DSP` (`🎙` en cada cámara):**
  - Efectos hardware nativos de Android en vivo: **NS** (supresión de ruido), **AGC** (control automático de ganancia) y **AEC** (cancelación de eco).
  - Procesador PCM en tiempo real: **Ganancia** (`-12` a `+18 dB` con limitador suave), **EQ de 3 bandas** (`Graves 120Hz`, `Medios 1kHz`, `Agudos 6kHz`) y **vúmetro en vivo (dBFS)**.

## v2.3.5 (versionCode 53)
- **Modales unificados en la Matriz (`Calibrar`, `Sync Config`, `Upgrade`):**
  - Los 3 comparten el mismo diseño compacto con tilde maestro superior (Todo/Ninguno), contador de seleccionadas, botón **⇄** (invertir selección) y **Cancelar**.
  - **Calibrar:** patrón seleccionable, filtro rápido **● LIVE** (solo transmitiendo), **Reset** y **Calibrar** sobre seleccionadas.
  - **Upgrade:** selector de equipo patrón de versión, filtro rápido **< Ver** (versión menor al patrón) y **Actualizar** sobre seleccionadas.
  - **Sync Config:** selección individual y **Sync** sobre seleccionadas.
- **Modal de Color / CCU compacto y sincronizado en vivo:** reorganizado en 2 columnas (3 filas, sin scroll y con auto-escala) y actualización automática de los sliders mientras está abierto al ejecutar **Calibrar** o **Reset**.

## v2.3.4 (versionCode 52)
- **Fix definitivo de sobreexposición al calibrar color:** se eliminó `SaturationFilterRender` de RootEncoder 2.8.2 del pipeline OpenGL, cuyo shader GLSL tenía un bug (`gl_FragColor = gl_FragColor + ...`) que duplicaba el brillo de toda la imagen apenas se activaba cualquier ajuste de color.

## v2.3.3 (versionCode 51)
- **Compatibilidad con Android 9 (API 28):** baja `minSdk` de 29 a 28 manteniendo `targetSdk = 35` y todas las optimizaciones de Android 10+.

## v2.3.2 (versionCode 50)
- **Estadísticas en vivo sobre el preview:** nueva línea superior translúcida dentro del recuadro de preview de cada cámara (`resolución/fps/codec • bitrate • RTT • Loss • temperatura • tiempo`), visible incluso con el preview en `Off` y con contraste automático más marcado cuando hay imagen detrás.

## v2.3.1 (versionCode 49)
- **Fix auto-calibración de color (sobreexposición):** separa la ganancia RGB (ahora normalizada por luminancia para corregir solo balance de blancos) del ajuste suave de brillo (`±0.15`) y contraste (`0.85–1.18`), e ignora píxeles quemados (`>240`) o negros puros (`<15`) al muestrear la imagen.

## v2.3.0 (versionCode 48)
- **Reescritura de perfiles y JSON remoto:**
  - **Perfil único de auto-conexión (`autoConnectProfile`):** reemplaza el flag `autoStart` por perfil por una única selección global (o ninguno) en la app, la web y el JSON remoto.
  - **Control determinista por `configRevision` + `force` + `replaceProfiles`:** al iniciar la app solo aplica el JSON si `configRevision` subió respecto al último aplicado (o si `force: true`), evitando pisar cambios locales en cada reinicio. Al presionar **Recargar** o **⬇ Sync Config** se aplica siempre a demanda.
  - **Sincronización selectiva desde la Matriz:** nuevo botón **⬇ Sync Config** en la barra superior con checkboxes para elegir exactamente qué cámaras actualizar.
  - **Perfil `default` conservado:** `1080p`, `25 fps`, keyframe `1s`, `4500 kbps`, `back_wide`, `aac_96_mono`.

## v2.2.3 (versionCode 47)
- **Video/Audio sin scroll:** mueve `ABR` a la misma fila de `Orient.` y `Audio`, y corrige el timing de `fitCfgModal()` tras mostrar el modal.

## v2.2.2 (versionCode 46)
- **Pestaña Video/Audio compacta:** reorganizada en 3 filas con etiquetas y opciones cortas para reducir la altura del modal web.
- **Indicador de batería enriquecido:** muestra color y estado en tiempo real (`🔌↑` verde si está energizado y cargando, `🔌` teal si está energizado/completo, `↓` ámbar o rojo si está descargando sin cable).

## v2.2.1 (versionCode 45)
- **Modal de config web auto-escalable:** `fitCfgModal()` escala el modal automáticamente para que entre sin scroll vertical incluso en bloques angostos (5–6 columnas).
- **Deslizador de desbloqueo más cómodo:** área táctil ampliada a `64dp` en `activity_main.xml`.
- **IP en el título de cada cámara** + **punto de estado (`LIVE` rojo / `WARN` ámbar / `IDLE` gris)** en la lista superior de cámaras de la Matriz.
- **Discovery más estable:** beacons cada `10 s` y timeout ampliado a `120 s` para que ninguna cámara desaparezca por un paquete UDP perdido.

## v2.2.0 (versionCode 44)
- **JSON remoto con flag `"force": true`:** al iniciar la app solo aplica el JSON remoto si la sección tiene `"force": true`; en caso contrario se aplica únicamente a demanda al presionar **Recargar** en la app o en la web.
- **Perfil `default` actualizado:** `1080p`, `25 fps`, keyframe `1s`, `4500 kbps`, lente `back_wide` (trasera wide) y audio `AAC 96k`.
- **Deduplicación de lentes:** elimina botones duplicados (ej. doble `F1` en Samsung `SM-A715F`) mediante `distinctBy { it.token }`.
- **Auto-ocultado persistente de barra de navegación:** si la barra de navegación reaparece (ej. al tocar mal el popup de actualización), se vuelve a ocultar automáticamente tras 1.5 s.

## v2.1.5 (versionCode 43)
- **Modales web alineados arriba (`flex-start`):** cambiar entre las pestañas `SRT`, `Video / Audio` y `Sistema` mantiene el modal siempre fijo en la misma posición superior.

## v2.1.4 (versionCode 42)
- **Espera de 5 segundos antes de apagar pantalla:** al iniciar, bloquear o volver a primer plano (`onResume`), la pantalla espera al menos 5 segundos con brillo legible antes de atenuarse a modo OLED.
- **Chequeos iniciales automáticos paso a paso:** elimina el popup complejo; si falta algún permiso o ajuste, abre directamente el ajuste correspondiente y al volver continúa automáticamente con el siguiente pendiente.
- **Matriz adaptativa 3x2 / 4x2 / 5x2 / 6x2:** ajusta automáticamente a 3 columnas (1–6 cámaras), 4 (7–8), 5 (9–10) o 6 columnas (11+).

## v2.1.3 (versionCode 41)
- **Indicador de upgrade en cada bloque:** si una cámara tiene una versión menor a otra de la LAN, su título en la Matriz muestra la versión en naranja con `⬆` (y al hacer clic permite actualizar esa cámara directo).

## v2.1.2 (versionCode 40)
- **Barra de navegación oculta:** re-aplica modo inmersivo (`enableImmersiveFullscreen()`) en `onResume()` y al desbloquear la pantalla (`setScreenLock`) para que los botones de navegación de Android no queden tapando los controles.

## v2.1.1 (versionCode 39)
- **Indicadores de versión en la Matriz web:** usando `versionCode` y `versionName` del paquete de descubrimiento, resalta en amarillo-anaranjado las cámaras con versión distinta a la del host y enciende el indicador `⚠ Host desactualizado` en el header si el host es menor a alguna otra cámara.

## v2.1.0 (versionCode 38)
- **Checklist guiado al iniciar:** verifica automáticamente antes de comenzar todos los requisitos (Cámara/Micrófono/Notificaciones, permiso para instalar actualizaciones APK de esta firma, Mostrar sobre otras apps, Batería sin restricciones y Play Protect desactivado) y guía con accesos directos a cada ajuste faltante.

## v2.0.4 (versionCode 37)
- **Calibración `Reset todas`:** agrega botón para resetear el color de todas las cámaras de la Matriz (incluida la cámara patrón).
- **Versión en el título de cada cámara:** muestra la versión (`vX.Y.Z`) junto al ID en el encabezado de cada tarjeta de la Matriz web.

## v2.0.3 (versionCode 36)
- **Configuración en 3 pestañas en el teléfono:** lleva el diseño web (`SRT`, `Video / Audio`, `Sistema`) al diálogo de Ajustes nativo de Android (`dialog_settings.xml` + `SettingsDialog`).
- **Brillo restaurado ante acciones externas:** `MainActivity` restaura `BRIGHTNESS_OVERRIDE_NONE` en `onPause()` y al perder foco (`onWindowFocusChanged(false)`), evitando que el instalador de APK (ej. disparado desde la web) u otras apps queden con brillo mínimo.

## v2.0.2 (versionCode 35)
- **Upgrade All en la Matriz web:** botón `⬆ Upgrade All` en la barra superior con modal de confirmación para actualizar **todas** las cámaras o **solo las distintas a la versión del host** (los beacons de discovery ahora incluyen `versionCode` y `versionName`).
- **Nombre por defecto con modelo del teléfono:** `ConfigStore` usa el modelo corto del dispositivo (`Build.MODEL`) cuando no hay nombre personalizado.
- **Grilla 4x4 automática:** si hay más de 6 cámaras en la Matriz, cambia automáticamente a 4 columnas para aprovechar mejor la pantalla.

## v2.0.1 (versionCode 34)
- **Control de IP local antes de conectar:** si el teléfono no tiene IP asignada (`0.0.0.0`), no intenta abrir SRT y muestra estado en rojo (`ERROR: Sin IP de red local asignada`).
- **UX de modales web:** `Enter` guarda en Configuración, `Escape` cierra cualquier modal, arrastrar selección de texto fuera del modal ya no lo cierra, y el modal de **Log** preserva la selección al refrescar + agrega botón **Copiar**.

## v2.0.0 (versionCode 33)
- **Fix crash `SocketException: Broken pipe`:** protege `handleClient()` en `RemoteWebServer` con `runCatching` para que cerrar o refrescar una pestaña del navegador nunca vuelva a cerrar la app.
- **Log de motivo de cierre del OS:** registra al arrancar `ActivityManager.getHistoricalProcessExitReasons()` (Android 11+: `LOW_MEMORY`, `ANR`, `CRASH_NATIVE`, `EXCESSIVE_RESOURCES`, etc.) además de `onLowMemory()` y `onTaskRemoved()`.
- **Nueva UI web broadcast:** panel manual **Color / CCU** (`🎨`) por cámara con sliders en vivo (Red, Green, Blue, Brillo, Contraste, Saturación y Exposición EV) y modal de **Configuración** rediseñado en 3 pestañas (`SRT`, `Video/Audio`, `Sistema`) + lentes compactos (`B1`, `BW`, `BT`, `F1`, `FW`).

## v1.9.0 (versionCode 32)
- **Auto-Calibración de Color en la Matriz web (`🎨 Calibrar`):** permite elegir la cámara patrón (referencia), seleccionar o deseleccionar qué cámaras calibrar y ajustar automáticamente su balance RGB, brillo y contraste en vivo mediante filtros GPU OpenGL (`RGBSaturationFilterRender`, `BrightnessFilterRender`, `ContrastFilterRender`) con botón de reset.

## v1.8.3 (versionCode 31)
- **Corrección de imagen de cabeza al iniciar (ej. OnePlus):** aplica `setStreamRotation(if (isUpsideDown) 180 else 0)` en `onCameraOpened()` (después de `prepareVideo()`) para que `prepareVideo()` no sobrescriba la rotación de 180° cuando el teléfono ya está montado invertido.

## v1.8.2 (versionCode 30)
- **Matriz web ultra-compacta:** ancho máximo de cada bloque fijado en 1/3 de pantalla (3 columnas en escritorio, 2 en tablet, 1 en móvil).
- **Tarjetas en 1 línea:** header compacto en 1 línea y barra de acciones rápidas en 1 sola línea con íconos (`▶/■`, `🔊/🔇`, `⚡`, `AE`, `AWB`, `IDR`, lentes abreviados `📷1/📷W/📷T/🤳1/🤳W`, `⚙`, `📋`).
- **Selector único de Preview FPS:** `Off`, `1`, `5` y `10 fps` (con caché de snapshot reducido a `85 ms`).

## v1.8.1 (versionCode 29)
- **Matriz web responsive y auto-altura:** los iframes ajustan automáticamente su altura mediante `ResizeObserver` + `postMessage` para no recortar controles y se apilan en pantallas angostas (`minmax(min(100%, 400px), 1fr)`).
- **Selector de FPS de preview:** desplegable en cada cámara para elegir `0.3`, `0.6` o `1.0 fps`.
- **Cambio de host en la barra superior:** links directos al index (`/`) de cada cámara descubierta.

## v1.8.0 (versionCode 28)
- **Interfaz web unificada tipo Matriz (`/` + `/card`):** entrar a cualquier cámara muestra la matriz de todas las cámaras descubiertas en la LAN mediante iframes ordenados siempre igual por `deviceId` ascendente, con controles rápidos en cada recuadro y la configuración general/perfiles en un modal (`⚙ Config`).
- **Pantalla principal:** muestra siempre el `ID` de dispositivo y la IP/puerto web local (`http://<IP>:<puerto>`).
- **Corrección de 180° (sin giros de 90°):** mantiene fija la orientación horizontal/vertical del perfil pero corrige automáticamente 180° si el teléfono se monta de cabeza.

## v1.7.3 (versionCode 27)
- **Orientación bloqueada en segundo plano:** desactiva `autoHandleOrientation` en `SrtStream` para respetar siempre la orientación fija del perfil (`landscape`/`portrait`) aunque la app esté en segundo plano y se gire el teléfono.

## v1.7.2 (versionCode 26)
- **JSON remoto sin caché de CDN:** `RemoteConfigFetcher` resuelve el último commit SHA en `api.github.com` cuando la URL apunta a `raw.githubusercontent.com`, evitando el retraso de 2–5 min del caché de Fastly al presionar **Recargar**.

## v1.7.1 (versionCode 25)
- **Log persistente (últimos 50 eventos):** guardado en `event_log.txt` para sobrevivir cierres o reinicios de la app, visible desde el botón **Log** en la web.
- **Registro automático de crashes:** `UncaughtExceptionHandler` guarda el motivo del crash (hilo, excepción, mensaje y archivo/línea) antes de cerrarse la app.

## v1.7.0 (versionCode 24)
- **ID de dispositivo** (8 caracteres derivado de `ANDROID_ID`): visible en Ajustes del celular (tocar para copiar) y en el encabezado de la consola web.
- **JSON remoto por dispositivo (`devices[id]`):** cada teléfono lee su propia sección (`cameraName`, `webPort`, `forceProfile`, `profiles`) con fallback a `devices.default`, y soporta `{id}` en la URL remota.
- **Preview web OFF por defecto** al abrir la consola web para ahorrar CPU/ancho de banda.

## v1.6.5 (versionCode 23)
- Corrige el crash (`CalledFromWrongThreadException`) al presionar **Transmitir** u otras acciones desde la consola web: todas las operaciones de `RemoteWebServer` (`handleAction` y `handleConfigSave`) ahora se ejecutan en el hilo principal (`runOnMainSync`), exactamente igual que desde la app Android.
- Hace `updateState()` thread-safe en `SrtStreamingService` para despachar siempre a la UI en el hilo principal.

## v1.6.4 (versionCode 22)
- Corrige el loop de reconexiones SRT: cada instancia de `SrtStream` queda asociada a un `engineGeneration` para descartar callbacks `onDisconnect()` obsoletos de motores anteriores.
- Habilita `setForceRender(true, fps)` en OpenGL para seguir enviando frames al codificador durante el cambio de lente sin provocar desconexión SRT, y secuencia correctamente la apertura de lentes físicos en `onCameraOpened()`.
- Agrega un log circular de los últimos 30 eventos (SRT y Camera2) accesible desde el botón **Log** con modal en la consola web.

## v1.6.3 (versionCode 21)
- El cambio de cámara/lente a demanda (desde la web o el celular) ahora se guarda directamente en el perfil activo, sincroniza el selector de cámara del formulario web y actualiza `currentConfig` en vivo sin desconectar SRT.
- Al guardar en la web, si solo cambió la cámara mientras transmite, realiza el cambio en vivo sin cortar la conexión.

## v1.6.2 (versionCode 20)
- Estabiliza el cambio de cámara/lente en vivo (desde el celular y desde la web): ejecuta `selectLens` en el hilo principal, resetea el recorte ePTZ al cambiar de sensor y aplica anti-banding + `requestKeyframe()` recién en `onCameraOpened()`.

## v1.6.1 (versionCode 19)
- Auto-updater sin caché de CDN: resuelve el último commit SHA de GitHub (`api.github.com`) y descarga `latest.json` y el APK directo por SHA, evitando la espera de 2–5 min de `raw.githubusercontent.com`.

## v1.6.0 (versionCode 18)
- Discovery automático en LAN por UDP Broadcast (puerto `2274`, beacon cada 30 s): las cámaras se descubren entre sí y aparecen en la barra superior de la web para cambiar de cámara con 1 clic.
- Botón **Preview ON/OFF** en la consola web para desactivar la captura de miniaturas y ahorrar CPU.

## v1.5.0 (versionCode 17)
- Consola Web remota embebida en el teléfono (puerto configurable, default `2273`, accesible en `http://<IP>:2273` incluso con pantalla apagada/bloqueada).
- Miniatura en vivo a 1 fps bajo demanda (0% CPU cuando no hay navegador abierto) con **ePTZ visual** (zoom digital + arrastrar para mover el centro del zoom + botón Centrar 1x).
- Acciones remotas sin desconectar: Play/Stop, Mute, Flash, cambio de lente, AE Lock, AWB Lock, forzar IDR, recargar JSON remoto y auto-update de APK.
- Telemetría remota en vivo: estado, bitrate, RTT, paquetes perdidos, batería (%) y temperatura (°C).
- Nombre de cámara configurable desde el celular y desde la web (se muestra en el título de la pestaña).

## v1.4.4 (versionCode 16)
- Corrige el repiqueteo (`tic tic tic`) del audio en OBS Studio cambiando `TimestampMode` a `BUFFER` (timestamps exactos de `MediaCodec` sin jitter de reloj de pared en MPEG-TS).

## v1.4.3 (versionCode 15)
- Corrige el problema de audio mudo / repiqueteo (`tic tic tic`): desmutea correctamente el micrófono al pasar de un perfil «Solo video» a uno con audio, desactiva AEC/NoiseSuppressor conflictivos y usa `48 kHz` nativo de Android/broadcast.

## v1.4.2 (versionCode 14)
- Blinda los perfiles guardados: `saveActiveConfig()` ya nunca sobrescribe perfiles guardados; los perfiles solo se modifican explícitamente al pulsar «Guardar y aplicar», «+ Nuevo» o cuando coinciden por nombre en el JSON remoto.

## v1.4.1 (versionCode 13)
- Corrige la reconexión automática tras una desconexión forzada: cada reintento reconstruye limpiamente el motor `SrtStream` (idéntico a pulsar Stop + Start) para garantizar reconexión inmediata.

## v1.4.0 (versionCode 12)
- Botón de transmisión rediseñado para mayor claridad: **Verde ▶ (Play)** para iniciar y **Rojo ■ (Stop)** para detener.
- Reintentos automáticos inteligentes mientras esté en modo transmitir: backoff incremental `1s → 2s → 3s → 4s → 5s` ante error de conexión/puerto no disponible y `1s → 2s → 3s` ante desconexión, reiniciando el contador a `1s` tras reconectar.

## v1.3.6 (versionCode 11)
- Migra automáticamente la URL remota anterior (`fdo.glamsi.com/srt`) hacia `https://raw.githubusercontent.com/joropito/Android-IP-Stream-Cam/main/config-example.json`.

## v1.3.5 (versionCode 10)
- Recuerda siempre el último perfil usado al abrir la app, tras actualizar el APK o al sincronizar el JSON remoto.
- Agrega el parámetro opcional `"forceProfile"` en el JSON remoto para forzar el cambio a un perfil específico al descargarlo.

## v1.3.4 (versionCode 9)
- Corrige el cambio de cámara al guardar un perfil (aplica el lente elegido en `CameraCallbacks.onCameraOpened()` sin condiciones de carrera).
- El popup de selección de cámara en vivo ahora marca la cámara actualmente activa.
- Nombres de lentes unificados (`Trasera • 1x`, `Trasera • Wide`, `Trasera • Tele`, `Frontal • 1x`, `Frontal • Wide`) entre Ajustes y el selector en vivo.

## v1.3.3 (versionCode 8)
- Auto-updater más confiable: evita caché de GitHub Raw (`?t=...`), usa nombre de archivo único con `sync()` a disco y valida el tamaño del APK antes de abrir el instalador de Android.

## v1.3.2 (versionCode 7)
- Corrige la selección de cámara/lente cuando se cambia desde Ajustes con la transmisión y la vista previa detenidas (aplica el lente configurado justo al iniciar `startStream` / `startPreview`).

## v1.3.1 (versionCode 6)
- Al presionar «Guardar y aplicar» en Ajustes, inicia o reconecta la transmisión SRT automáticamente siempre (aunque estuviera detenida o sin cambios).

## v1.3.0 (versionCode 5)
- Siempre se trabaja sobre un perfil activo (`default` protegido contra borrado); se reemplazó «Guardar perfil» por «+ Nuevo» y «Guardar y aplicar» guarda directo en el perfil activo.
- Reconexión automática al aplicar una nueva configuración en vivo.
- Resoluciones filtradas según soporte real de Camera2 del dispositivo con fallback automático a la inmediata inferior compatible (guardado en el perfil).
- Códec recomendado automáticamente según hardware detectado (`H.264` / `H.265`).
- Popup selector de cámara/lente más ancho y con etiquetas cortas sin overflow.
- URL de perfiles remotos por defecto apuntando a `config-example.json` en el repo público.

## v1.2.1 (versionCode 4)
- Bloqueo automático de pantalla al iniciar transmisión en modo `autoStart`.
- Pantalla bloqueada 100% negra (OLED apagado); al tocar muestra el estado y deslizador de alto contraste por 5 segundos.
- Auto-update apuntando al repositorio público `joropito/Android-IP-Stream-Cam`.

## v1.2.0 (versionCode 3)
- Auto-inicio al encender el teléfono en primer plano tipo kiosk (`BootReceiver`) con solicitud de todos los permisos necesarios.
- Sincronización de perfiles remotos por URL antes de conectar (sobrescribe por nombre, agrega nuevos, conserva locales) con opción `autoStart` por perfil.
- FPS anti-flicker 50 Hz (PAL 25/50) y 60 Hz (NTSC 30/60) con `CONTROL_AE_ANTIBANDING_MODE` por hardware.
- Tokens de cámara independientes del modelo (`back_main`, `back_wide`, `back_tele`, `front_main`, `front_wide`).
- Keyframe (GOP) configurable (`1s–5s`) + `requestKeyframe()` automático al conectar y cambiar de lente.
- UI OLED de bajo consumo (vista previa apagada por defecto + auto-apagado tras 5 min) y bloqueo con deslizador.

## v1.1.0 (versionCode 2)
- Auto-update integrado desde GitHub (`Releases/latest.json` + `Releases/SrtCam-latest.apk`).
- Selector de lente gran angular (Wide), perfiles precreados `default` y `test`, `TimestampMode.CLOCK` y modo Solo video corregido.

## v1.0.0 (versionCode 1)
- Primera versión liviana Android 10+ con RootEncoder (`SrtStream`), Camera2 + MediaCodec por hardware, perfil H.264 Baseline de baja latencia, Foreground Service y controles en vivo.
