# Traductor de reuniones

> *Aplicación web instalable que transcribe una reunión en directo, la traduce al momento y genera un acta en Markdown lista para resumir con IA. Sin cuentas, sin claves de API y sin guardar audio.*

![Demostración: transcripción y traducción en directo](docs/demo.gif)

**Qué problema resuelve**

En una reunión en un idioma que no dominas necesitas entender en directo lo que se dice.
Al terminar, además, hace falta un acta fiable de quién dijo qué.
Esta app transcribe, traduce en directo y saca el acta en Markdown, sin cuentas, sin claves y sin guardar nunca audio.

Código privado; este repositorio es un escaparate.

---

## Vídeo

[▶ Ver la demostración completa (56 s)](https://ivanmm-profesional.github.io/traductor-reuniones/docs/video/traductor-reuniones.mp4) · [MP4 en el repositorio](docs/video/traductor-reuniones.mp4)

## Capturas

| | |
|---|---|
| ![Inicio](docs/capturas/01-inicio-dos-modos.png) | ![Reunión en directo](docs/capturas/02-reunion-en-directo.png) |
| *Inicio: modo Traducción (dos columnas) o Reunión (un idioma). Un toque y empieza a escuchar.* | *Reunión en directo: cada frase aparece mientras se dice, con su traducción y quién habla.* |
| ![Revisión](docs/capturas/03-revision-corregir-frase.png) | ![Acta](docs/capturas/04-acta-markdown.png) |
| *Revisión antes del acta: se corrige una frase y se vuelve a traducir.* | *Acta en Markdown con la transcripción, la traducción e instrucciones para resumirla con IA.* |

<p align="center"><img src="docs/capturas/05-vista-movil.png" alt="Vista móvil" width="300"><br><em>En el móvil, el original y la traducción van uno encima del otro, con letra grande.</em></p>

Demostración con una reunión inventada y participantes de ejemplo. Para grabarla, el micrófono se sustituyó por un guion de texto; la traducción es la real del navegador.

## Cómo funciona

- **Escucha y transcribe en directo** con el reconocimiento de voz de Chrome, que necesita conexión. Se reanuda sola si se corta y avisa con una pantalla grande si se para.
- **Traduce en directo** con el traductor integrado de Chrome, que funciona dentro del propio equipo. En Android usa un modelo abierto que también funciona dentro del aparato.
- **Supervisión humana:**
  - quién habla lo marca la persona con un toque, porque la app no distingue voces;
  - antes de sacar el acta, la revisión permite reasignar frases, solas o por tramos, corregir el texto y volver a traducirlo.
- **Privacidad:** nunca guarda audio. Solo guarda texto, en el propio aparato, con una copia de seguridad cada 3 segundos. Sin cuentas, claves ni servicios de pago.
- **Acta lista para resumir:** el Markdown lleva instrucciones para que un asistente de IA saque decisiones, tareas y pendientes. Una regla le prohíbe atribuir a nadie las frases que nadie ha asignado.
- **Se instala como app** en Windows y Android. Tiene un registro de diagnóstico de los cortes que no guarda nada de lo que se dice.

## Tecnologías

- **Aplicación web instalable:** HTML, CSS y JavaScript sin marcos de trabajo, con manifiesto web y service worker.
- **Reconocimiento de voz:** Web Speech API.
- **Traducción:** Translator API de Chrome, que traduce en el equipo; en Android, Transformers.js con modelos Opus-MT.
- **Otras APIs del navegador:** Wake Lock API, para que la pantalla no se apague, y almacenamiento local.

---

Más proyectos en [github.com/IvanMM-Profesional](https://github.com/IvanMM-Profesional) · [LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b)

© 2026 Iván Miura Márquez. Todos los derechos reservados.
