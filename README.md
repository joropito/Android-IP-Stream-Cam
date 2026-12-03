# SRT Cam (`Android-IP-Stream-Cam`)

Aplicación Android liviana (**Android 10+ / API 29+**) para transmitir video y audio de la cámara del dispositivo por **SRT (Secure Reliable Transport)** hacia **OBS Studio**, **vMix**, **GoStream** u otros receptores SRT.

Diseñada para teléfonos antiguos o dedicados:
- **APK ultraliviano (~4.3 MB en release)** sin librerías nativas C++ ni Google Play Services.
- **Kotlin nativo + XML clásico (`ViewBinding`)** con **Camera2 + `MediaCodec` por hardware** (`H.264 Baseline` sin B-frames / `H.265`).
- **Auto-inicio al encender el teléfono** (`BootReceiver`) con perfil `default`, sincronización de perfiles remotos por URL JSON y **auto-update** desde GitHub.
- **UI OLED de mínimo consumo** (vista previa apagada por defecto con auto-apagado a los 5 min) y **bloqueo de pantalla negro puro** con deslizador al tocar.
- **FPS anti-flicker 50 Hz (PAL 25/50) y 60 Hz (NTSC 30/60)** con anti-banding por hardware y **tokens de lente** (`back_main`, `back_wide`, `back_tele`, `front_main`, `front_wide`).

## Descarga rápida (Repo público de releases)
- APK más reciente: `https://raw.githubusercontent.com/joropito/Android-IP-Stream-Cam/main/Releases/SrtCam-latest.apk`
- Manifiesto de actualización: `https://raw.githubusercontent.com/joropito/Android-IP-Stream-Cam/main/Releases/latest.json`
- Ejemplo de perfiles remotos: `https://raw.githubusercontent.com/joropito/Android-IP-Stream-Cam/main/config-example.json`
- Historial de cambios: [CHANGELOG.md](CHANGELOG.md)

## Configuración en receptores

### OBS Studio (Fuente multimedia / Media Source)
1. Agrega una **Fuente multimedia** (*Media Source*).
2. **Desmarca** *Archivo local* (*Local File*).
3. En **Entrada (*Input*)**, usa:
   ```text
   srt://0.0.0.0:9000?mode=listener&latency=20000
   ```
   *(La latencia en OBS/FFmpeg va en **microsegundos**: `20000` = 20 ms para LAN/Wi-Fi 5 GHz, `200000` = 200 ms para redes con jitter).*
4. **Formato de entrada (*Input Format*):** `mpegts`
5. **Búfer de red (*Network Buffering*):** `0 MB`
6. **Opciones de FFmpeg (*FFmpeg Options*) — Sugerencia para mínima latencia:**
   ```text
   fflags=nobuffer flags=low_delay analyzeduration=0 probesize=500000
   ```
   - `fflags=nobuffer`: evita que FFmpeg acumule paquetes en búfer antes de decodificar.
   - `flags=low_delay`: fuerza al decodificador H.264/H.265 a entregar cada cuadro de inmediato sin cola de reordenamiento.
   - `analyzeduration=0`: elimina la espera inicial de varios segundos analizando el stream.
   - `probesize=500000`: tamaño mínimo de lectura inicial (~500 KB) para detectar PAT/PMT y cabeceras SPS/PPS sin perder el primer keyframe *(usar valores muy bajos como `32` puede provocar `non-existing PPS 0 referenced` porque un paquete MPEG-TS mide 188 bytes)*.
7. **Decodificación por hardware:** si notas ~1–2 s extra de retraso en Windows, prueba **desactivarla** en esa fuente.

### Prueba rápida con `ffplay`
```bash
ffplay -autoexit -fflags nobuffer -flags low_delay -probesize 500000 -analyzeduration 0 -sync ext -framedrop -i "srt://0.0.0.0:9000?mode=listener&latency=20000"
```
*(`-autoexit` cierra la ventana automáticamente al detener la transmisión desde el celular).*

### vMix
1. **Añadir entrada** → **Stream / SRT** → **SRT (Listener)**.
2. Puerto `10000` (o `9000`), latencia `20–80 ms` en LAN.

### GoStream
1. Configura la entrada SRT del GoStream en modo **Listener** (ej. puerto UDP `9000`).
2. En **SRT Cam**, apunta a la IP local del GoStream y el mismo puerto UDP.

## Compilación (repo privado)

Requisitos: JDK 17+, Android SDK (API 35) y Gradle 8.8+.

```bash
gradle testDebugUnitTest
gradle assembleRelease
```

El APK release se genera en `app/build/outputs/apk/release/app-release.apk`.
