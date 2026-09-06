# Troubleshooting

🌐 Idioma: [English](../TROUBLESHOOTING.md) | Español

## CUDA out of memory

- Confirma que `--lowvram` esté activado.
- Mantén `--fp16-vae` activado y no añadas `--cpu-vae` para este perfil probado.
- Reduce primero la resolución y después el número de frames. El resultado con 8 GB es específico del hardware.
- Cierra otras aplicaciones que utilicen la GPU y reinicia ComfyUI para limpiar las allocations en caché.
- Desactiva Spectrum temporalmente para determinar si interviene su historial de memoria u otro nodo.

## Crashes de Windows `0xC0000005`

Este es un crash nativo de tipo access violation, por lo que la causa exacta depende del driver, el build de PyTorch/CUDA, la revisión de ComfyUI y los custom nodes cargados. Prueba lo siguiente en orden:

1. Reinicia ComfyUI y ejecuta la baseline de menor memoria.
2. Actualiza el driver NVIDIA y ComfyUI en un entorno controlado.
3. Confirma que las revisiones de los custom nodes sean compatibles con tu revisión de ComfyUI.
4. Reduce la resolución y los frames, y evita otras aplicaciones que consuman mucha GPU.
5. Guarda la salida de la consola de ComfyUI y los detalles de Windows Event Viewer antes de informar del crash.

## RAM del sistema insuficiente

Spectrum está configurado para utilizar almacenamiento de historial `system_ram`, y la máquina probada tiene 16 GB de RAM. Cierra las aplicaciones que consuman mucha memoria, mantén activado el page file de Windows y reduce la resolución o los frames si el sistema empieza a paginar intensamente. Otra máquina puede necesitar más RAM incluso con la misma capacidad de VRAM.

## Faltan custom nodes

Instala y reinicia ComfyUI con ambos repositorios indicados en [INSTALLATION.md](INSTALLATION.md):

- `ComfyUI-ClipProj` proporciona `ClipProjApply`.
- `ComfyUI-Spectrum-MiniMax-H3` proporciona `SpectrumApplyMiniMaxH3`.

`MiniMaxH3ImageToVideo` y `ModelAttentionBackend` son nodos nativos de ComfyUI en un build actual compatible con H3. Si faltan, actualiza ComfyUI en lugar de sustituir el graph por nodos no relacionados.

## Faltan modelos

Comprueba los nombres exactos y las carpetas en [MODELS.md](MODELS.md). Las causas más habituales son:

- Se colocó un archivo en `models/checkpoints/` en lugar de `models/diffusion_models/`.
- El text encoder se colocó en la carpeta incorrecta o se cargó con el tipo equivocado.
- La matriz ClipProj se puso en `models/vae/` en lugar de `models/clip_projections/`.
- Se cambió un nombre de archivo sin cambiar el loader correspondiente.
- No se reinició ComfyUI después de añadir un modelo.

## Rutas de modelos incorrectas o dropdowns sin resolver

Usa los valores de los dropdowns de ComfyUI, no rutas absolutas privadas. El workflow público solo contiene nombres de modelos y placeholders genéricos para los frames. Si un dropdown está vacío, actualiza/reinicia ComfyUI y verifica la estructura de carpetas en [MODELS.md](MODELS.md).

## 25 steps provocan inestabilidad

No utilices 25 steps como recomendación para este perfil de 8 GB. Ese ajuste provocó inestabilidad en el sistema probado. Empieza con 20 steps, Euler y el Simple scheduler.

## La generación falla en la configuración máxima

Reduce la resolución o el número de frames. La configuración documentada de 480x864 / 158 frames es un máximo probado para una RTX 4060 Laptop concreta, no una promesa para todas las GPU de 8 GB. Comprueba también que las imágenes first y last frame sean válidas y que los modelos y nodos requeridos se carguen sin warnings.
