# Guía de audio y sonido — Videos REDIXC

Úsala en todos los videos de REDIXC para que la voz y el sonido sean siempre iguales.

## 1. Voz en off (siempre la misma)

| Parámetro | Valor |
|---|---|
| Motor | Kokoro TTS v1.0 (paquete Python `kokoro-onnx`), funciona sin internet |
| Voz | **`em_alex`** (masculina, español) |
| Idioma | `lang="es"` |
| Velocidad | `speed=1.0` |
| Modelo | `kokoro-v1.0.onnx` y `voices-v1.0.bin` |
| Descarga del modelo | `https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.onnx` y `.../voices-v1.0.bin` |

Instalación: `pip install kokoro-onnx soundfile scipy`

### Estilo del texto
- Tono cercano, amable y positivo: un recordatorio, nunca un regaño.
- Háblale al cliente de "tú" ("te recordamos", "tu pago", "tu servicio").
- Frases cortas, de 2 a 7 segundos cada una. Genera una frase por escena.
- Usa comas para marcar pausas naturales (por ejemplo: "es el día ocho, de cada mes").
- Escribe los números con letra ("ocho", no "8").

### Pronunciación fija
- Para que la voz diga bien el sitio web, escribe **redixc.net** como **"rédix ce, punto net"**.
- Cierre habitual: "Visita nuestra página: rédix ce, punto net."

### Si se usa otra herramienta (ElevenLabs, etc.)
> Voz masculina adulta, cálida y amable, acento mexicano neutro. Tono cercano y positivo, como un recordatorio amistoso, no un regaño. Ritmo moderado y claro, con énfasis en fechas y en "a tiempo".

## 2. Música de fondo
- La música se genera con código, así que no tiene problemas de derechos de autor. El script es `tts/mix.py`.
- Estilo corporativo, suave y optimista: 100 BPM, acordes Do – Sol – La menor – Fa.
- Capas: pad suave, arpegio tipo pluck en corcheas, bombo suave en los tiempos 1 y 3, y shaker a contratiempo.
- Entrada de 1 s y salida de 2.5 s al final del video.

## 3. Efectos
- Un "whoosh" suave unos 0.2 s antes de cada cambio de escena.
- No uses más efectos, para no saturar el audio.

## 4. Mezcla
- La voz manda: va normalizada al 85 % del pico.
- Cuando habla la voz, la música baja automáticamente un 55 % aprox. (ducking).
- La voz empieza unos 0.4–0.7 s después de que entra su escena y debe terminar antes de que la escena salga.
- Si una frase no cabe, alarga la escena; no aceleres la voz.
- Volumen final: **-15 LUFS** con pico real de -1.5 dB
  (`ffmpeg -af loudnorm=I=-15:TP=-1.5:LRA=11`).
- Exporta a 48 kHz estéreo, AAC 192 kbps.

## 5. Formato de video (referencia)
- 1080×1920 (9:16), 30 fps, H.264, `+faststart`.
- Paleta azul REDIXC (#1553c4 / #2a74ea / #13306b), fuente Inter.
- Pie de página con "Visita nuestra página / www.redixc.net".

## Archivos de referencia (carpeta del proyecto de video; aún no están en este repo)
- `index.html`: plantilla animada (escenas y tiempos en `const S`)
- `render.js`: renderiza el video (`node render.js video`)
- `tts/gen.py`: genera las frases de voz (`python3 tts/gen.py em_alex 1.0`)
- `tts/mix.py`: genera la música y los whooshes, y mezcla la voz con ducking
