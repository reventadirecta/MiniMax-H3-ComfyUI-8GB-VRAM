# Rendimiento

🌐 Idioma: [English](../PERFORMANCE.md) | Español

Este registro es deliberadamente conservador. No se inventa ningún tiempo de generación cuando no se ha registrado una medición exacta.

## Configuración probada recomendada

- Resolución: 480x864
- Frames: 158
- FPS: 24
- Duración: ~6,6 segundos
- Steps: 20
- Sampler: Euler
- Scheduler: Simple
- Resultado: Stable
- Notas: Equilibrio recomendado entre calidad y rendimiento

480x864 es actualmente la configuración probada recomendada para lograr un buen equilibrio entre calidad de imagen, estabilidad y tiempo de generación. También pueden funcionar resoluciones superiores, aunque el tiempo de generación y los requisitos de memoria/offload aumentan significativamente. Todavía no se ha establecido una resolución superior máxima definitiva.

## Configuraciones registradas

| Resolución | Frames | Steps | Resultado | Tiempo aproximado | Notas |
|---|---:|---:|---|---|---|
| 480x864 | 158 | 20 | Stable | pendiente de tiempo exacto | Equilibrio recomendado entre calidad y rendimiento |
| 544x960 | 158 | 20 | Stable | se observaron 10-11+ minutos; tiempo exacto pendiente | Prueba de mayor resolución, significativamente más lenta |

La prueba 544x960 también terminó correctamente en la configuración NVIDIA RTX 4060 Laptop / 8 GB VRAM / 16 GB RAM. No había disponible ningún log persistente de ComfyUI con una línea `Prompt executed in ... seconds` inequívocamente correspondiente a esta ejecución exacta, por lo que la tabla registra intencionadamente el intervalo observado en lugar de inventar un tiempo exacto.

El tiempo de generación no escala necesariamente de forma lineal con el número de píxeles. Cuando una GPU de 8 GB se acerca a su límite de memoria, la actividad de offload y de la RAM del sistema puede aumentar de forma desproporcionada y hacer que las ejecuciones de mayor resolución sean sustancialmente más lentas.

## Defaults del workflow

El workflow publicado conserva los defaults actuales del workflow de origen: 608x352, 124 frames, 20 steps, Euler y el Simple scheduler. Esos valores forman parte del workflow copiado y son independientes de las configuraciones benchmark registradas arriba. En este repositorio no se publica ningún tiempo exacto de render para los defaults del workflow.

## Cómo añadir una medición

Al registrar una ejecución nueva, mantén fijos los siguientes valores o anota cualquier cambio:

- GPU y VRAM disponible.
- RAM del sistema y si había otras aplicaciones abiertas.
- Versiones de ComfyUI, PyTorch, CUDA/driver y custom nodes.
- Resolución, número de frames, FPS, steps, sampler y scheduler.
- Si Spectrum estaba activado y qué attention backend se utilizó.
- Tiempo de pared desde que se añade la ejecución a la cola hasta que se guarda el vídeo.
- Si el resultado terminó correctamente y era utilizable visualmente.
