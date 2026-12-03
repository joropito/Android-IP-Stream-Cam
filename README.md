# SRT Cam (`IP-Stream-Cam`)

Aplicación Android liviana (**Android 10+ / API 29+**) para transmitir video y audio de la cámara del dispositivo por **SRT (Secure Reliable Transport)** hacia **OBS Studio**, **vMix**, **GoStream** u otros receptores SRT.

Diseñada específicamente para teléfonos antiguos o dedicados:
- **APK ultraliviano (~4.3 MB en release)** sin binarios nativos C++ ni Google Play Services.
- **Kotlin nativo + XML clásico (`ViewBinding`)** y codificación **Camera2 + `MediaCodec` por hardware**.
- **Foreground Service + WakeLock + Modo pantalla negra** (doble toque para despertar) para evitar cortes y sobrecalentamiento.
- **Bitrate adaptativo** (`QueueAwareBitrateAdapter`), reconexión automática, perfiles guardados e importación directa de URLs `srt://...`.

## Configuración rápida en receptores

### OBS Studio
1. Agrega una **Fuente multimedia**.
2. Desmarca **Archivo local**.
3. En **Entrada**, usa:
   ```text
   srt://0.0.0.0:9000?mode=listener&latency=200000
   ```
4. En **SRT Cam**, configura la IP de tu PC, puerto `9000` y latencia `200 ms` (Stream ID vacío).

### vMix
1. **Añadir entrada** → **Stream / SRT** → **SRT (Listener)**.
2. Puerto `10000`, latencia `200 ms`.
3. En **SRT Cam**, configura la IP del PC con vMix, puerto `10000` y latencia `200 ms`.

### GoStream
1. Configura la entrada SRT del GoStream en modo **Listener** (ej. puerto UDP `9000`).
2. En **SRT Cam**, apunta a la IP local del GoStream y el mismo puerto UDP.
