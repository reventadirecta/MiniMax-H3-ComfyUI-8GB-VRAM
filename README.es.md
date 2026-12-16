# MiniMax H3 ComfyUI - Workflow para 8 GB de VRAM

🌐 Idioma: [English](README.md) | Español

Workflow FL2V de MiniMax H3 para ComfyUI, optimizado y probado para GPUs con 8 GB de VRAM. Incluye ajustes low-VRAM, generación de vídeo con first/last frame, configuración de modelos, resoluciones probadas y notas de rendimiento.

Este repositorio contiene una adaptación personalizada creada y probada específicamente para ejecutar MiniMax H3 FL2V con recursos reducidos. Es un workflow de la comunidad, no una versión oficial de MiniMax ni de ComfyUI.

## Hardware probado

- RTX 4060 Laptop
- 8 GB VRAM
- 16 GB RAM del sistema
- Windows
- ComfyUI

8 GB VRAM es el hardware probado para este workflow, no una garantía universal para todas las GPU con 8 GB. Los resultados pueden variar según el modelo de GPU, la RAM disponible, los drivers, la versión de PyTorch, la versión de ComfyUI, las versiones de los custom nodes y las aplicaciones en segundo plano.

## Configuración probada recomendada

- 480 × 864
- 158 frames
- ~6,6 segundos a 24 FPS
- 20 steps
- Euler
- Simple scheduler

480 × 864 es actualmente la configuración probada recomendada para lograr un buen equilibrio entre calidad de imagen, estabilidad y tiempo de generación. También pueden funcionar resoluciones superiores, aunque el tiempo de generación y los requisitos de memoria/offload aumentan significativamente. Todavía no se ha establecido una resolución superior máxima definitiva.

El workflow incluido conserva los defaults actuales del workflow de origen: 608 × 352 y 124 frames, con 20 steps Euler/Simple. Cambia la resolución y el número de frames solo después de confirmar que tu equipo tiene suficiente VRAM y RAM del sistema.

## Qué incluye

- Conditioning FL2V con First Frame + Last Frame.
- 20 sampling steps con Euler y el Simple scheduler.
- `ModelAttentionBackend` configurado para ComfyKitchenAttention.
- Spectrum activado, utilizando RAM del sistema para almacenar su historial.
- Un text encoder Qwen3-VL 4B pequeño más ClipProj en lugar del text encoder H3 más grande.
- Un workflow JSON limpio, con placeholders genéricos para los frames y sin medios ni pesos de modelos incluidos.

Abre [el workflow](workflows/MiniMax_H3_FL2V_8GB_VRAM.json) en ComfyUI después de instalar los nodos nativos/custom requeridos y descargar los modelos indicados en [docs/MODELS.md](docs/es/MODELS.md).

## Quick Start

1. Actualiza ComfyUI a una versión con soporte nativo para MiniMax H3 FL2V.
2. Instala los dos repositorios de custom nodes descritos en [docs/INSTALLATION.md](docs/es/INSTALLATION.md): `ComfyUI-ClipProj` y `ComfyUI-Spectrum-MiniMax-H3`.
3. Descarga los archivos exactos de modelos indicados en [docs/MODELS.md](docs/es/MODELS.md). No los descargues dentro de este repositorio.
4. Importa el workflow en ComfyUI.
5. Sube o selecciona tus propios first y last frame en los dos nodos `LoadImage`. La copia pública usa los placeholders no personales `first_frame.png` y `last_frame.png`; no se incluyen imágenes de origen.
6. Confirma los dropdowns de modelos, el prompt, la resolución, el número de frames, el sampler y el scheduler; después, añade una generación a la cola.

El runtime low-VRAM probado utiliza `--lowvram`, mantiene el video VAE en la GPU con `--fp16-vae` y no usa `--cpu-vae`. Consulta [docs/INSTALLATION.md](docs/es/INSTALLATION.md) para los detalles de configuración y [docs/TROUBLESHOOTING.md](docs/es/TROUBLESHOOTING.md) para los modos de fallo.

## Limitaciones importantes

Este workflow está ajustado alrededor de una configuración concreta de un portátil Windows. En otra máquina puede requerir menor resolución, menos frames u otros ajustes. En particular, 25 steps provocaron inestabilidad en el sistema probado de 8 GB y no se recomiendan aquí; empieza con 20 steps.

El workflow también puede probarse con resoluciones superiores a 480 × 864. Espera tiempos de generación sustancialmente más largos y mayores requisitos de memoria/offload o de RAM del sistema a medida que aumenta la resolución. El escalado observado no es necesariamente lineal con el número de píxeles cuando una GPU de 8 GB está cerca de su límite de memoria.

El workflow depende de las firmas de nodos y los formatos de modelo disponibles en las versiones de ComfyUI/custom nodes indicadas. Un nodo o modelo ausente impedirá ejecutar el graph; el repositorio no incluye código ni pesos de terceros.

## Documentación

- [Instalación](docs/es/INSTALLATION.md)
- [Modelos y rutas de modelos](docs/es/MODELS.md)
- [Registro de rendimiento](docs/es/PERFORMANCE.md)
- [Troubleshooting](docs/es/TROUBLESHOOTING.md)

## Licencia y componentes de terceros

Desde el 16 de diciembre de 2026, las aportaciones propias del titular en este repositorio se ofrecen bajo la [licencia PolyForm Noncommercial 1.0.0](LICENSE) (SPDX: `PolyForm-Noncommercial-1.0.0`). Consulta [NOTICE](NOTICE) para conocer la titularidad y el alcance. Se permite el uso no comercial conforme a los términos de la licencia.

El uso comercial de material disponible exclusivamente bajo esta licencia, incluido el alojamiento de pago, los servicios monetizados en la nube y la distribución comercial, requiere una licencia comercial independiente y por escrito de Ando ([@reventadirecta](https://github.com/reventadirecta)). Las condiciones comerciales se negocian individualmente; este aviso no concede ninguna licencia comercial.

El material publicado anteriormente bajo MIT, incluida la [versión inmediatamente anterior a este cambio](https://github.com/reventadirecta/MiniMax-H3-ComfyUI-8GB-VRAM/tree/ea4ff39a99eb9b599ed361f874231d5fb33ad691), conserva los permisos MIT ya concedidos. Este cambio no revoca esos permisos ni restringe los derechos otorgados de forma independiente por licencias de origen.

Los pesos de modelos, el material de terceros y los componentes de terceros siguen sujetos a sus respectivas licencias.

El checkpoint H3, el text encoder cuantizado, el video VAE, la proyección ClipProj, ComfyUI y los custom nodes son proyectos separados. Revisa la licencia y las condiciones de uso de cada fuente upstream antes de descargarlos o utilizarlos, especialmente para trabajos comerciales.
