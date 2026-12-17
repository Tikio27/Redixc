# Guía de audio y sonido — Videos REDIXC

Úsala en todos los videos de REDIXC para que la voz y el sonido sean siempre iguales.

## 1. Voz en off (siempre la misma)

### Voz oficial: Google AI Studio (Gemini TTS), voz **Sadachbia**

Desde diciembre de 2026 esta es la voz de todos los videos de REDIXC (la usó por primera vez el video del Sorteo de Navidad 2026).

| Parámetro | Valor |
|---|---|
| Herramienta | Google AI Studio → **Generate speech** (Gemini TTS) |
| Voz | **Sadachbia** |
| Salida | WAV, 24 kHz, mono |

**Instrucciones de estilo (copiar tal cual):**

```text
Voz masculina adulta, cálida, amable y alegre, con acento mexicano neutro. Tono festivo navideño, cercano y positivo, como un anuncio amistoso para clientes de un proveedor de internet. Ritmo moderado y claro, con énfasis en las fechas, en los premios y en la palabra "gratis". Haz una pausa breve entre cada párrafo. Pronuncia "Redixc" como "RÉ-dixk" y "Botanet" como "bo-ta-NET".
```

Adapta solo lo que dependa del tema del video (por ejemplo "tono festivo navideño", "énfasis en los premios"); lo demás (voz, acento, calidez, ritmo, pronunciación) no cambia.

**Cómo generarla:**
1. Escribe el texto con **un párrafo por escena**, separados por una línea en blanco.
2. Genera **todo el texto en una sola petición** (la cuota gratuita es de unas 10 peticiones al día).
3. Para montarlo, corta el audio en las pausas entre párrafos
   (`ffmpeg -af silencedetect=noise=-40dB:d=0.35`) y coloca cada parte en su escena.
   Las pausas cortas (`d=0.15`) marcan las frases dentro de un párrafo y sirven para sincronizar las animaciones.

Por API: la clave de AI Studio debe enviarse en el encabezado `x-goog-api-key` para usar el modelo nativo y todas las voces (incluida Sadachbia). Con `Authorization: Bearer` solo funciona el endpoint compatible con OpenAI y únicamente con 8 voces.

### Voz de respaldo (sin internet): Kokoro `em_alex`

Úsala solo si no se puede usar Gemini.

| Parámetro | Valor |
|---|---|
| Motor | Kokoro TTS v1.0 (paquete Python `kokoro-onnx`) |
| Voz | `em_alex` (masculina, español) |
| Idioma | **`lang="es-419"`** (español latinoamericano). Con `lang="es"` pronuncia la "c" y la "z" como en España ("feliθes", "diθiembre"). |
| Velocidad | `speed=1.0` |
| Modelo | `kokoro-v1.0.onnx` y `voices-v1.0.bin` |
| Descarga del modelo | `https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.onnx` y `.../voices-v1.0.bin` |

Instalación: `pip install kokoro-onnx soundfile scipy`

Con Kokoro: escribe "antigüedad" como "antigwedad" y no pongas comas dentro de las fechas ("veinte de diciembre").

### Estilo del texto
- Tono cercano, amable y positivo: un recordatorio, nunca un regaño.
- Háblale al cliente de "tú" ("te recordamos", "tu pago", "tu servicio").
- Frases cortas, de 2 a 7 segundos cada una. Genera una frase por escena.
- Usa comas para marcar pausas naturales, pero nunca dentro de una fecha (escribe "el veinte de diciembre", no "el veinte, de diciembre").
- Escribe los números con letra ("ocho", no "8").

### Pronunciación fija
- Redixc se pronuncia **"RÉ-dixk"**; Botanet, **"bo-ta-NET"**.
- Con Gemini (Sadachbia): escribe "Redixc" y "redixc punto net" en el texto; las instrucciones de estilo ya indican la pronunciación.
- Con Kokoro: escribe **"rédix ce, punto net"** para el sitio web.
- Cierre habitual: "Visita nuestra página: redixc punto net."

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
