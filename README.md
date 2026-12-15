# Juego de la Vida de Conway

Explora cómo evoluciona una población de células y compara la simulación secuencial con la que reparte las filas entre hilos.

**Tecnologías** · Python 3, Tkinter, threading y Matplotlib.

## Cómo ejecutarlo

Con Tkinter disponible, inicia la simulación y pulsa **Iniciar**. Para comparar versiones, ejecuta también `python juego_vida_paralelo.py`.

~~~sh
python -m pip install matplotlib
python juego_vida_secuencial.py
~~~

[Guía detallada](GUIA.md)

## Captura

![Tablero y controles de la simulación secuencial](captura.png)
