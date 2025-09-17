# Práctica 1 - VC

Este documento recoge el desarrollo de la primera práctica de la asignatura **Visión por Computador**. En esta práctica se realizan **5 tareas**, cada una enfocada en el manejo de imágenes y vídeo con Python, utilizando librerías especializadas para el tratamiento y visualización de datos visuales.


## Autores

- Jesus Santacruz Martín-Delgado
- Roberto Tejero Martín

## Librerías utilizadas

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

- **OpenCV (cv2):** Se encarga de la captura, procesamiento y visualización de imágenes y vídeo en tiempo real.

- **NumPy (np):** Permite manipular de forma eficiente los datos de las imágenes.

- **Matplotlib (plt):** Se usa para mostrar imágenes y gráficos de manera sencilla.

---

## Tarea 1 - Generar un tablero de ajedrez

En esta primera tarea se nos pide **crear una imagen** que simule un tablero de ajedrez, con casillas blancas y negras distribuidas de manera uniforme.

El procedimiento fue:

1. Crear una imagen completamente negra con NumPy.

2. Utilizar dos bucles anidados para rellenar las casillas blancas en la posición correspondiente.

3. Mostrar la imagen resultante con matplotlib.

### Fragmento de código

```python
#Dibuja las casillas blancas sobre el fondo negro
for i in range(8):
    for j in range(8):
        if (i + j) % 2 == 0:
            chess_img[i * alto_casilla:(i + 1) * alto_casilla, j * ancho_casilla:(j + 1) * ancho_casilla] = 255
```

---

## Tarea 2 - Crear una imagen estilo Mondrian

El objetivo de esta tarea era reproducir una composición inspirada en una composición de Mondrian, usando figuras geométricas simples.

El proceso consistió en dibujar múltiples rectángulos de diferentes tamaños y colores sobre una imagen, y luego añadir un borde negro alrededor de cada uno de ellos.

### Fragmento de código

```python
# Dibuja el cuadro Azul y su contorno
cv2.rectangle(modrian_img, (ancho // 4, 0), (ancho, (alto // 5)*4), (0, 0, 255), -1)
cv2.rectangle(modrian_img, (ancho // 4, 0), (ancho, (alto // 5)*4), (0, 0, 0), 3)
```

---

## Tarea 3 - Modificar valores de un plano de la imagen

En esta tarea se trabajó directamente sobre una imagen cargada, alterando **los valores de sus canales de color**.

Las modificaciones aplicadas fueron:

- Eliminar el canal rojo.

- Invertir el canal azul.

- Aumentar la intensidad del canal verde.

### Fragmento de código

```python
# Eliminar el canal rojo
imagen[:, :, 2] = 0

# Invertir el canal azul
imagen[:, :, 0] = 255 - imagen[:, :, 0]

# Aumentar la intensidad del verde
imagen[:, :, 1] = cv2.add(imagen[:, :, 1], 50)
```

---

## Tarea 4 - Detectar píxeles más claros y oscuros

El propósito de esta tarea fue **encontrar el píxel más claro y el más oscuro en una imagen**, y dibujar círculos en esas posiciones para resaltarlos.

El procedimiento consistió en recorrer la imagen en escala de grises, calculando la media de los valores de los píxeles para determinar los máximos y mínimos. Además, se planteó la opción de trabajar no solo a nivel de píxel individual, sino también sobre bloques de 8x8 píxeles, lo que permite variar la precisión.

### Fragmento de código

```python
# Recorrer bloques y buscar máximos y mínimos
for y in range(0, h-bloque_size):
    for x in range(0, w-bloque_size):
        bloque = gris_img[y:y+bloque_size, x:x+bloque_size]
        mean_val = np.mean(bloque)

        if mean_val < min_mean:
            min_mean = mean_val
            min_pos = (x, y)

        if mean_val > max_mean:
            max_mean = mean_val
            max_pos = (x, y)
```

---

## Tarea 5 - Propuesta de Pop Art

En la última tarea se propuso crear un efecto de **Pop Art en tiempo real usando la cámara web**. Esto se logró detectando bordes en cada fotograma y superponiéndolos en negro, simulando un estilo de cómic básico.

### Fragmento de código

```python
# Escala de grises para detección de bordes
gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

# Detección de bordes con Canny
edges = cv2.Canny(gray, 50, 150)

# Pinta los bordes en la imagen original
frame[edges > 0] = [0, 0, 0]
```

---

## Fuentes

- Documentación de numpy (https://numpy.org/doc/2.2/index.html)
- Copilot con Chat GPT (https://chatgpt.com)
