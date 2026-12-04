![otto-balance](https://github.com/szabolcsdombi/otto-simulator/assets/11232402/4f91bdd1-c552-4c7b-aed5-abfd349dfcbd)
# OTTO Simulator

![otto-balance](https://github.com/szabolcsdombi/otto-simulator/assets/11232402/4f91bdd1-c552-4c7b-aed5-abfd349dfcbd)

Simulador físico 3D interactivo para el robot bípedo **OTTO**, impulsado por **Bullet Physics** y **ZenGL**, compilado a **WebAssembly (Pyodide)** para ejecutarse directamente en el navegador web.

## Características principales

* **Simulación física real (300 Hz):** Modela masas, inercia, gravedad, fricción y límites articulares reales mediante Bullet Physics (`btMultiBody`).
* **Editor Python en el navegador (`/editor/`):** Permite escribir y probar algoritmos de caminata y baile en tiempo real sin riesgo de dañar servos físicos.
* **Modo interactivo (`/play/`):** Control en vivo mediante teclado (teclas `1`–`6` para rutinas predefinidas con mezcla suave) y soporte para Gamepad.
* **Dos perfiles de superficie:** Entorno estándar (`Otto-v0`, fricción `0.6`) y baja fricción (`OttoLowFriction-v0`, fricción `0.1`).
* **Despliegue contenerizado:** Listo para compilar y servir localmente mediante Docker y Nginx.

## Estructura del proyecto

```text
├── Dockerfile              # Compilación multi-etapa (Emscripten, Pyodide, Webpack, Nginx)
├── nginx.conf              # Configuración del servidor web
├── modules/
│   ├── ottosim/            # Extensión C++ con Bullet Physics y renderizador ZenGL
│   ├── canvas/             # Puente de gráficos y entrada (teclado/gamepad) para WebAssembly
│   ├── window/             # Ventana nativa OpenGL (solo Windows)
│   └── main/               # Rutinas base (motion.py), demo local y exportador de frames
└── src/                    # Frontend en React + TypeScript y scripts de ejemplo
