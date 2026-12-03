# Estilos de ilustración para video

El cuerpo de un video del loop son **las pantallas reales** del producto. Este catálogo
es para lo que no es pantalla: la apertura, el cierre, una transición entre secciones o
un personaje que acompaña. Si la pieza no lleva nada de eso, no se elige estilo.

## Reglas

- **Un estilo por proyecto, elegido una vez.** Queda en `state.md` (`estilo_video`) y lo
  reusan todas las piezas, igual que la dirección estética. Mezclar dos estilos en un
  mismo video se lee como dos productos.
- **Los colores salen del design system**, no del estilo. El estilo decide cómo se
  dibuja y cómo se mueve; la paleta y la tipografía ya están decididas.
- **Esto dice qué se ve.** Cómo se anima sin romper el render lo dice
  `hyperframes-animation`: la animación sale del tiempo del timeline, nunca de un reloj
  ni de un azar sin semilla. Una imperfección "al azar" se fija por pose con una semilla;
  si no, cada render sale distinto.
- **Piezas cortas en bucle.** Una apertura o un personaje en reposo rinde más como un
  ciclo de pocos segundos cuyo último cuadro empalma con el primero (4 s a 30 cuadros
  por segundo son 120 cuadros) que como una animación larga.
- **Sin marcas ajenas.** Ningún estilo imita los personajes, los juguetes ni el trazo
  reconocible de una marca o de un estudio.

## Catálogo

| Estilo | Cuándo conviene | Costo de armado |
|--------|-----------------|-----------------|
| `vector-plano` | Producto serio o de gestión. Es el que se elige si no hay motivo para otro | bajo |
| `cuento-ilustrado` | Producto cercano, para personas no técnicas; tutoriales con tono cálido | medio |
| `plastilina` | Producto para chicos, familia o comercio de barrio; un personaje con carácter | medio |
| `pixel-art` | Producto con guiño a juegos o a comunidad técnica | bajo |
| `low-poly` | Hay que mostrar un objeto o un espacio en tres dimensiones | alto |

### `vector-plano`
Formas llenas sin degradados ni contornos. Dos o tres colores de la paleta y un neutro.
El movimiento usa las duraciones y curvas de los tokens de motion: la ilustración se
mueve como se mueve la app. Las figuras se arman con pocas piezas que rotan desde sus
articulaciones; no se deforman.

### `cuento-ilustrado`
Fondo con textura de papel, relleno que no llega justo al borde del contorno y un
contorno irregular que "hierve": se redibuja con una variación mínima cada tres o
cuatro cuadros, aunque la figura esté quieta. Ritmo lento y pocas cosas moviéndose a
la vez.

### `plastilina`
Volúmenes redondeados, sombra suave y una textura leve de huellas. La pose cambia cada
dos cuadros, no en cada uno: ese salto es lo que hace que se lea como animación cuadro
por cuadro. Cada pose lleva una imperfección chica y fija (un borde apenas corrido).
Nada se desliza: todo avanza a saltos.

### `pixel-art`
Se dibuja en una grilla chica y se escala por un número entero sin suavizado: para un
vertical de 1080×1920, una grilla de 135×240 escalada por 8. Paleta corta, tomada del
design system. Las cosas se mueven de a píxeles enteros de la grilla y los ciclos
tienen pocos cuadros.

### `low-poly`
Tres dimensiones con pocas caras y sombreado plano por cara, sin suavizar. Una luz
direccional y una ambiente alcanzan. La cámara se mueve poco: una órbita lenta. Es el
más caro de renderizar; se justifica cuando lo que se muestra es un objeto o un lugar,
no para un personaje que podría ser plano.

## Formato

- **Presentación o tutorial**: horizontal, el formato del resto de la pieza.
- **Recorte para redes**: vertical de 1080×1920, una sola idea, bucle corto.
