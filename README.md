# OTTO Simulator

![otto-balance](https://github.com/szabolcsdombi/otto-simulator/assets/11232402/4f91bdd1-c552-4c7b-aed5-abfd349dfcbd)

Simulador físico 3D interactivo para el robot bípedo **OTTO**, impulsado por **Bullet Physics** y **ZenGL**, compilado a **WebAssembly (Pyodide)** para ejecutarse directamente en el navegador web.

## Características principales

* **Simulación física real ($300\text{ Hz}$):** Modela masas, inercia, gravedad, fricción y límites articulares reales mediante Bullet Physics (`btMultiBody`).
* **Editor Python en el navegador (`/editor/`):** Permite escribir y probar algoritmos de caminata y baile en tiempo real sin riesgo de forzar o dañar los servos físicos.
* **Modo interactivo (`/play/`):** Control en vivo mediante teclado (teclas `1` a `6` para rutinas predefinidas con transición suave) y soporte para Gamepad.
* **Dos perfiles de superficie:** Entorno estándar (`Otto-v0`, fricción `0.6`) y baja fricción (`OttoLowFriction-v0`, fricción `0.1`).
* **Despliegue contenerizado:** Listo para compilar y servir localmente mediante Docker y Nginx.

## Estructura del proyecto

```text
├── Dockerfile              # Compilación multi-etapa (Emscripten, Pyodide, Webpack, Nginx)
├── nginx.conf              # Configuración del servidor web
├── patch.py                # Incrusta home.js en dist/index.html tras el build
├── modules/
│   ├── ottosim/            # Extensión C++ con Bullet Physics y renderizador ZenGL
│   ├── canvas/             # Puente de gráficos y entrada (teclado/gamepad) para WebAssembly
│   ├── window/             # Ventana nativa OpenGL (solo Windows)
│   └── main/               # Rutinas base (motion.py), demo local y exportador de frames
└── src/                    # Frontend en React + TypeScript y scripts de ejemplo
```

## Referencia de articulaciones y mapeo a servos físicos

El método `env.step(action)` recibe una lista de 4 valores en **radianes**, limitados internamente entre $-\frac{\pi}{2}$ y $+\frac{\pi}{2}$ ($-90^\circ$ a $+90^\circ$ respecto a la posición neutra `0.0`):

| Índice | Articulación (`ottosim.cpp`) | Eje físico | Rango simulador | Equivalente SG90 |
| :--- | :--- | :--- | :--- | :--- |
| `0` | Pierna Izquierda (`leg_L`) | Z (giro) | $-\frac{\pi}{2}$ a $+\frac{\pi}{2}\text{ rad}$ | $0^\circ$ a $180^\circ$ (centro $90^\circ$) |
| `1` | Pie Izquierdo (`foot_L`) | Y (inclinación) | $-\frac{\pi}{2}$ a $+\frac{\pi}{2}\text{ rad}$ | $0^\circ$ a $180^\circ$ (centro $90^\circ$) |
| `2` | Pierna Derecha (`leg_R`) | Z (giro) | $-\frac{\pi}{2}$ a $+\frac{\pi}{2}\text{ rad}$ | $0^\circ$ a $180^\circ$ (centro $90^\circ$) |
| `3` | Pie Derecho (`foot_R`) | Y (inclinación) | $-\frac{\pi}{2}$ a $+\frac{\pi}{2}\text{ rad}$ | $0^\circ$ a $180^\circ$ (centro $90^\circ$) |

### Conversión a servos físicos (SG90)

Para traducir cualquier ángulo del simulador a un robot OTTO físico:

$$\theta_{\text{servo}} = 90 + \text{dir} \cdot \left(\text{action}[i] \times \frac{180}{\pi}\right) + \text{trim}_i$$

Donde:
* $\text{dir} \in \{+1, -1\}$ ajusta el sentido de giro según la orientación física del servo.
* $\text{trim}_i$ es la compensación de calibración mecánica en grados para que el robot quede alineado en `0.0`.

## Instalación y ejecución con Docker

### 1. Construir la imagen

> **Nota:** La primera compilación descarga Pyodide (`0.23.4`), Emscripten (`3.1.32`) y compila Bullet Physics a WebAssembly, por lo que puede tardar varios minutos.

```bash
docker build -t otto-simulator .
```

### 2. Ejecutar el servidor local

```bash
docker run -d -p 8080:80 --name otto-sim otto-simulator
```

### 3. Abrir en el navegador

* **Inicio / Demo:** `http://localhost:8080/`
* **Editor de código Python:** `http://localhost:8080/editor/`
* **Control interactivo:** `http://localhost:8080/play/`

## Controles en modo Play (`/play/`)

* **Teclas `1` a `6`:**
  * `1`: Saltar (`jump`)
  * `2`: Bailar (`dance`)
  * `3`: Balanceo (`balance`)
  * `4`: Girar a la izquierda (`turn_left`)
  * `5`: Girar a la derecha (`turn_right`)
  * `6`: Caminar (`walk`)
* **Gamepad:** Los joysticks izquierdo y derecho controlan directamente las piernas y los pies.
* **Reset:** Reinicia la posición del robot en el entorno físico.

## Notas técnicas

* **Gestión de memoria en `reset()`:** En `modules/ottosim/ottosim/ottosim.cpp`, la función `OttoEnv_release()` aún no libera los punteros de Bullet Physics. Para sesiones interactivas en el navegador no representa problema, pero debe implementarse si se planea ejecutar entrenamiento masivo por episodios.
* **Ejecución nativa de escritorio:** El módulo `modules/window/window.cpp` utiliza APIs de Win32 (`Windows.h`, `opengl32`, `dwmapi`), por lo que `modules/main/main.py` solo funciona de forma nativa en Windows. Para Linux, macOS o uso en red local, se recomienda la versión web en Docker.

## Licencia y créditos

Basado en el proyecto original [otto-simulator](https://github.com/szabolcsdombi/otto-simulator) creado por **Szabolcs Dombi** (2023), distribuido bajo licencia **MIT**. Consulta el archivo `LICENSE` para más detalles.
