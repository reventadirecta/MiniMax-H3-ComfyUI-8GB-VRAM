# Instalación

🌐 Idioma: [English](../INSTALLATION.md) | Español

Esta guía presupone una instalación de ComfyUI en Windows con soporte nativo para MiniMax H3. El workflow utiliza nodos nativos de ComfyUI para el graph H3 y dos paquetes de nodos externos:

- [`ComfyUI-ClipProj`](https://github.com/nicolab28/ComfyUI-ClipProj) para `ClipProjApply`.
- [`ComfyUI-Spectrum-MiniMax-H3`](https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3) para `SpectrumApplyMiniMaxH3`.

El workflow actual también usa `MiniMaxH3ImageToVideo` y `ModelAttentionBackend`, que son nodos nativos de una instalación actual de ComfyUI. Si falta alguno de esos nodos nativos, actualiza ComfyUI antes de investigar el workflow.

## 1. Instalar los custom nodes

Desde el directorio `custom_nodes` de tu instalación de ComfyUI:

```powershell
cd C:\path\to\ComfyUI\custom_nodes
git clone https://github.com/nicolab28/ComfyUI-ClipProj.git
git clone https://github.com/xmarre/ComfyUI-Spectrum-MiniMax-H3.git
```

Reinicia ComfyUI después de instalar o actualizar custom nodes. `ComfyUI-ClipProj` documenta que no tiene requisitos adicionales de `pip`; sigue las instrucciones upstream de Spectrum si tu método de instalación informa de requisitos adicionales.

Usa `ComfyUI-ClipProj` 0.1.13 o posterior para la matriz de proyección v3 `-mlp` utilizada por este workflow. Las versiones anteriores no cargan correctamente ese formato de matriz.

## 2. Instalar los archivos de modelos

Descarga los cuatro archivos indicados en [MODELS.md](MODELS.md) desde sus fuentes upstream y colócalos en las carpetas exactas de modelos de ComfyUI. El repositorio no contiene pesos de modelos de forma intencionada.

La matriz ClipProj requerida debe corresponder al encoder 4B. El workflow utiliza el tipo de loader `krea2` y `mmh3-4b-ClipProj-v3-mlp.safetensors`.

## 3. Iniciar ComfyUI para el perfil low-VRAM probado

Usa las opciones de lanzamiento apropiadas para tu instalación de ComfyUI. El perfil probado es:

```text
--lowvram --fp16-vae
```

Mantén el video VAE en la GPU y no añadas `--cpu-vae`. Si tu build de ComfyUI expone ComfyKitchenAttention como opción de inicio, actívala según la documentación de esa build; el workflow selecciona `comfy kitchen attention` mediante `ModelAttentionBackend`.

No trates estos flags como una garantía de éxito en todas las tarjetas de 8 GB. Deja suficiente RAM del sistema disponible para ComfyUI y para el almacenamiento de historial `system_ram` de Spectrum.

## 4. Importar y preparar el workflow

1. Abre [workflows/MiniMax_H3_FL2V_8GB_VRAM.json](../../workflows/MiniMax_H3_FL2V_8GB_VRAM.json) en ComfyUI.
2. En `CARGAR FIRST FRAME`, sube o selecciona la imagen que quieres usar como first frame.
3. En `CARGAR LAST FRAME`, sube o selecciona la imagen que quieres usar como last frame.
4. Comprueba que los loaders resuelvan los nombres exactos de archivo indicados en [MODELS.md](MODELS.md).
5. Empieza con 20 steps, Euler, Simple y la resolución/número de frames que se ajusten a tu equipo.
6. Añade el workflow a la cola.

El JSON publicado contiene únicamente los nombres genéricos `first_frame.png` y `last_frame.png` para evitar publicar nombres de archivos locales. Sustitúyelos en la interfaz por tus propias imágenes; las imágenes de origen no forman parte de este repositorio.

## 5. Verificar el graph antes de una ejecución larga

El graph debe contener 18 nodos y 19 links, incluidos:

- `UNETLoader` → `ModelAttentionBackend` → `MiniMaxH3SigmaShift` → `SpectrumApplyMiniMaxH3`.
- `CLIPLoader` → `ClipProjApply` → `MiniMaxH3ImageToVideo`.
- `VAELoader` alimentando el nodo de conditioning H3 y `VAEDecode`.
- Dos nodos `LoadImage` conectados a las entradas de first frame y last frame.
- `BasicScheduler` configurado en `simple` con 20 steps y `KSamplerSelect` configurado en `euler`.
