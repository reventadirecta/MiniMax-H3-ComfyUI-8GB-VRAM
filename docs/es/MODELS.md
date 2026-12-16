# Modelos

🌐 Idioma: [English](../MODELS.md) | Español

No subas pesos de modelos a este repositorio. Descárgalos de las fuentes upstream indicadas a continuación y colócalos en las carpetas locales de modelos de ComfyUI.

## Archivos requeridos

| Función | Nombre de archivo exacto | Carpeta de ComfyUI | Fuente upstream |
|---|---|---|---|
| Modelo de difusión H3 FL2VA | `minimax_h3_fl2va_pruned_w4a8_mixed.safetensors` | `ComfyUI/models/diffusion_models/` | [`starsfriday/MiniMax-H3-w4a8`](https://huggingface.co/starsfriday/MiniMax-H3-w4a8) |
| Text encoder Qwen3-VL 4B | `qwen3vl_4b_int8_convrot.safetensors` | `ComfyUI/models/text_encoders/` | [`Stick9190/qwen3vl_4b_int8_convrot`](https://huggingface.co/Stick9190/qwen3vl_4b_int8_convrot) |
| Video VAE de MiniMax H3 | `minimax_h3_video_vae_int8_convrot.safetensors` | `ComfyUI/models/vae/` | [`Kijai/MiniMax-H3-experimental`](https://huggingface.co/Kijai/MiniMax-H3-experimental) |
| Matriz ClipProj H3 4B | `mmh3-4b-ClipProj-v3-mlp.safetensors` | `ComfyUI/models/clip_projections/` | [`NicoLab28/ClipProj-MiniMax-H3`](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3) |

Los valores de los loaders del workflow ya están configurados con estos nombres de archivo. Si eliges otra quantization compatible, actualiza el loader correspondiente en ComfyUI y registra el cambio para poder reproducirlo.

## Estructura de carpetas

Tu instalación local debería contener una estructura similar a esta:

```text
ComfyUI/
└── models/
    ├── diffusion_models/
    │   └── minimax_h3_fl2va_pruned_w4a8_mixed.safetensors
    ├── text_encoders/
    │   └── qwen3vl_4b_int8_convrot.safetensors
    ├── vae/
    │   └── minimax_h3_video_vae_int8_convrot.safetensors
    └── clip_projections/
        └── mmh3-4b-ClipProj-v3-mlp.safetensors
```

## Notas de compatibilidad

- El modelo de difusión H3 lo carga `UNETLoader`.
- El text encoder se carga mediante `CLIPLoader` con el tipo `krea2` y después pasa por `ClipProjApply`.
- La matriz ClipProj 4B debe emparejarse con un encoder Qwen3-VL 4B. No uses una matriz 8B con este workflow sin cambiar el encoder y validar el graph.
- El VAE es el video VAE utilizado tanto por `MiniMaxH3ImageToVideo` como por `VAEDecode`.
- Este graph solo genera vídeo y no necesita un audio VAE: la entrada de audio de `CreateVideo` está intencionadamente sin conectar.

## Licencias y procedencia

Los archivos anteriores son artefactos de terceros y no están cubiertos por la licencia de las aportaciones propias de este repositorio. La model card de W4A8 identifica una licencia comunitaria de MiniMax H3; el repositorio ClipProj identifica sus matrices como MIT; los artefactos cuantizados de Qwen y VAE tienen sus propios términos y procedencia. Lee cada repositorio fuente/model card y la licencia del modelo base antes de usarlos.

El proyecto original MiniMax H3 y la información oficial del modelo están disponibles en [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3). La información del modelo H3 reempaquetado por ComfyUI está disponible en [Comfy-Org/MiniMax-H3](https://huggingface.co/Comfy-Org/MiniMax-H3), pero los nombres exactos de archivos low-VRAM de este workflow proceden de las fuentes de terceros indicadas arriba.
