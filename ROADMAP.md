# Simtrack · pendientes

Backlog de la app iOS y estado del sistema.

## Hecho

- [x] **Dashboard superpuesto al tracking**: `TrackingView` ya no se desmonta
      al cambiar de pestaña (barra de pestañas propia + capas superpuestas), así
      ARKit sigue enviando la pose con el dashboard abierto.
- [x] **Pantalla del iPhone siempre encendida** mientras la app está en primer
      plano (`isIdleTimerDisabled`), para que iOS no corte ARKit al bloquearse
      el móvil.
- [x] **Descubrimiento automático del PC** por UDP 4245 (respuesta con IP,
      puerto de tracking y de SimHub), sin IPs escritas a mano.
- [x] **Recentrado desde el iPhone** por UDP 4243.
- [x] **Auriculares (receptor)**: la pestaña «Auriculares» ya tiene receptor y
      modelo de datos; falta el envío real desde el PC.

'## PC (repo Simtrack.Bridge)

'### Estado 1.2.2 (libfreenect)

> Limitaciones del hardware y tareas abiertas del puente: `PROBLEMAS.md` en el
> repo Simtrack.Bridge (near mode, calibracion, sincronia, intentos descartados).


- [x] Calidad de profundidad (mediana+MAD) con fallback a la estimacion facial.
- [x] Registro CSV de poses crudas por fuente para comparar Kinect e iPhone.
- [x] Corregido el desplazamiento de YuNet (escala X) y la relacion 4:3.
- [x] Z por tamano de cara validada con profundidad (125 cm estables).
- [x] Pitch geometrico por proporciones del rostro (solvePnP lo confundia
      con traslacion: 13 grados medidos frente a 90 reales).
- [x] Guardas de pose y suavizado; comparacion con iPhone via CSV.'

- [x] **Captura por libfreenect** con driver libusbK: RGB + IR conmutables y
      profundidad en mm simultáneas.
- [x] **Detección híbrida**: YuNet sobre RGB (24-29 fps) y Haar+LBF sobre IR
      cuando baja la luz (6-8 fps), ambos con ROI de profundidad y filtro de
      ruido temporal.
- [x] **Calibración guiada** sin la fase de barrido de motor del SDK.
- [x] Instalador 1.1.1 con freenect, libusb, YuNet, OpenCV y modelos.

## PC (repo Simtrack.Bridge) - histórico'

Ya no depende solo del iPhone:

- [x] **Kinect v1 por infrarrojos** con la API nativa de `Kinect10.dll`
      (la DLL 1.8.0.0 instalada no expone `InfraredFrame`): funciona a oscuras,
      con detector Haar + 68 puntos LBF + `solvePnP`.
- [x] **Ventana de seguimiento 320x240** (4× menos píxeles) siguiendo la cabeza
      y **CLAHE** para contraste local.
- [x] **Reducción del SDK**: la app arranca el puente del Kinect en modo IR
      (`KinectMode: "ir"`), sin esqueleto.
- [x] **Entrada de tracker externo** por UDP 4247 (formato OpenTrack).
- [x] **Instalador Windows** (`dist\SimtrackBridge-1.0.0-beta-Setup.exe`) con la
      app, el puente, los modelos, OpenCV y el Kinect Runtime oficial opcional.

## Siguiente

- [ ] Subir los FPS del modo IR (objetivo 25-30 Hz): reducir modelo LBF a los
      6 puntos de `solvePnP` y/o alternar el ajuste de 68 puntos.
- [ ] Calibración guiada también en modo IR (el barrido de motor ya existe en
      modo SDK).
- [ ] Telemetría real de los auriculares (Sony) por UDP 4244.
- [ ] Fase 2: integración del Sony Head Tracker (IMU) y filtro complementario en
      `PoseFusion`.
- [ ] Botón para volver a lanzar el descubrimiento del PC desde ajustes.
- [ ] Mostrar en la app la IP del PC descubierta (para diagnóstico).
- [ ] Elegir el puerto de SimHub desde la app si no es el 8888.
