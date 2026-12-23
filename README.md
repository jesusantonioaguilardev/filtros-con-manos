# Filtros con las manos

Cuatro filtros de cámara que controlas con gestos. Se abren en el navegador, sin instalar nada.

**[Probar ahora](https://jesusantonioaguilardev.github.io/filtros-con-manos/)** (en computadora o teléfono)

![Vista previa de los filtros](img/portada.jpg)

## Efectos

### Colapso

Dos esferas deforman la imagen: una empuja y la otra jala. Al juntarlas forman un agujero negro.

| Gesto | Efecto |
|---|---|
| Levantar el índice izquierdo | Repulsión |
| Levantar la mano derecha | Atracción |
| Juntar las dos esferas un segundo | Agujero negro |
| Mover o separar las manos | Lo mueve o lo agranda |
| Cerrar el puño | Lo apaga |

![Repulsión y atracción](img/esferas.jpg)
![Agujero negro](img/colapso.jpg)

### Elástico

Pellizca en el aire frente a tu cuerpo, jala y abre los dedos. Tu cuerpo se estira y regresa rebotando.

![Cara estirada](img/elastico.jpg)

### Neón

Cada pellizco abre un cuadro que sigue tus manos. Dentro, la imagen se vuelve neón y el fondo se convierte en una ciudad nocturna. También funciona tocando la pantalla.

![Cuadros neón](img/neon.jpg)

### Camaleón

Toca un objeto con el índice y deja el dedo quieto hasta que se cierre el aro. Tu piel toma su color y su textura. Para recuperarla, mantén el puño cerrado un segundo. También puedes tocar el objeto en la pantalla.

![Piel con otra textura](img/camaleon.jpg)

## Privacidad

El video se procesa en tu dispositivo y no se envía a ningún servidor. Al abrir la página se descargan la biblioteca y los modelos de detección, así que necesitas internet.

## Usarlo en tu computadora

Descarga el repositorio y abre `index.html` en Chrome o Edge. En un teléfono, la cámara solo funciona desde un enlace `https`.

Puedes cambiar la fuerza, el tamaño y el rebote en `CFG`, al inicio del código de `index.html`.

## Cómo funciona

- [MediaPipe](https://github.com/google-ai-edge/mediapipe) detecta las manos, la silueta del cuerpo y la piel en un hilo aparte.
- WebGL2 deforma y colorea la imagen en la tarjeta gráfica.
- Todo está en un solo archivo HTML, sin proceso de compilación.

Las imágenes de muestra vienen del modo **Probar sin cámara**.
