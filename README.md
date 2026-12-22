# Detección de carril en video con OpenCV

Sistema que detecta, cuadro a cuadro, las dos líneas que delimitan el carril en videos grabados desde el interior de un auto, y genera un nuevo video con ambos límites marcados en azul. Usa visión por computadora clásica (bordes, región de interés y transformada de Hough), sin deep learning.

![Demo de la detección de carril](docs/demo_carril.gif)

> Trabajo práctico de **Procesamiento de Imágenes I**, Tecnicatura Universitaria en Inteligencia Artificial (FCEIA, UNR), 2026.
> Trabajo grupal: Tomás Colombo, Franco Cerana, Juan Manuel Ayala y Manuel Ibarbia.

## Cómo funciona

1. **Preprocesamiento**: escala de grises, suavizado gaussiano 5 × 5 y bordes con Canny.
2. **Región de interés**: una máscara en forma de trapecio deja solo la calzada frente al vehículo y descarta cielo, árboles, carteles y otros autos.
3. **Segmentos de recta**: transformada de Hough probabilística (`cv2.HoughLinesP`).
4. **Filtrado y ajuste**: los segmentos se clasifican en izquierdos y derechos según el signo de la pendiente, se descartan los inconsistentes y cada límite se ajusta con una regresión lineal ponderada.
5. **Salida**: video con el carril marcado y una ventana interactiva de 3 × 3 que muestra cada etapa del procesamiento con sus métricas.

El sistema resuelve casos difíciles como líneas discontinuas, marcas de carriles vecinos y juntas del pavimento que generan segmentos falsos.

## Tecnologías

Python · OpenCV · NumPy

## Cómo correrlo

```bash
python -m venv ../venv-carril
../venv-carril/bin/python -m pip install numpy==1.26.4 opencv-python==4.10.0.84
../venv-carril/bin/python parte_1a.py
```

En Windows reemplazá `../venv-carril/bin/python` por `..\venv-carril\Scripts\python`.

Opciones:

- `parte_1a.py Assets/ruta_1.mp4 --output-dir salidas`: procesa un video específico.
- `--start-paused`: arranca pausado para recorrer las etapas cuadro a cuadro.
- `--no-display`: procesa sin ventana gráfica y muestra las métricas en la terminal.

Controles de la ventana: `espacio` pausa o reanuda, `n` avanza un cuadro y `q` sale.

Los videos procesados se guardan en `salidas/`. El informe completo está en [`Informe_TP3.pdf`](Informe_TP3.pdf).

## Estructura

```
├── parte_1a.py        # Punto de entrada: lectura y escritura de video, CLI y ventana interactiva
├── procesamiento.py   # Grises, suavizado, Canny, región de interés y Hough
├── deteccion.py       # Agrupación de segmentos y ajuste de cada límite del carril
├── visualizacion.py   # Métricas por cuadro, reporte en consola y grilla de etapas
├── Assets/            # Videos de entrada
└── salidas/           # Videos con el carril detectado
```

## Mi aporte

✏️ **[COMPLETAR: qué partes hiciste vos.]**
