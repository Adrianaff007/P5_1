# Optimización de escena VR en Unreal Engine 5

## Escena utilizada
* **Asset:** Wabi Sabi Interior
* **Fab:** https://fab.com/s/b5e539f72442
* **Motor:** Unreal Engine 5 (OpenXR / Meta XR Simulator)

## Comparativa de rendimiento (Antes vs. Después)

Las mediciones se han tomado en **Previsualización VR** desde el mismo punto de vista usando `stat fps`, `stat unit` y `stat rhi`, además de la ventana **Estadísticas** (`Primitive Stats` y `Texture Stats`).

| Métrica | Antes (`escena-inicial`) | Después (`main`) | Diferencia |
| :--- | :---: | :---: | :--- |
| **FPS** | 50,14 | 46,31 *(50,63 sin `stat rhi`)* | -3,83 (+0,49 sin overlay) |
| **Frame time** | 19,95 ms | 21,60 ms *(19,75 ms sin `stat rhi`)* | +1,65 ms (-0,20 ms sin overlay) |
| **Draw Calls (`Draws`)** | 832,70 | 941,97 | +109,27 |
| **Primitivas** | 29 733 830 | 3 362 181 | -88,7 % |
| **Vértices** | 55 019 452 | 4 071 063 | -92,6 % |
| **Triángulos (`Sum Tris`)** | 8 101 216 | ~1 000 000 | -87,6 % |
| **Memoria de texturas 2D** | 428,31 MB | 149,44 MB | -64,9 % |

## Cambios realizados

### Iluminación
* Se desactivaron **Lumen** y **Virtual Shadow Maps** en los ajustes del proyecto para quitar el cálculo dinámico de luz indirecta y sombras virtuales.
* Se cambiaron las luces principales a movilidad **Estática** y se añadió un **Lightmass Importance Volume** cubriendo la habitación para hornear la iluminación con Lightmass.

### Texturas
* Desde `Texture Stats` se localizaron las texturas a 4K/2K, las que tenían resoluciones que no eran potencia de dos (`3000x3000`, `2880x3960`, `1101x1100`) y las que estaban sin comprimir (`PF B8G8R8A8`).
* Se limitó el **Maximum Texture Size** a `1024` en paredes y suelos, y a `512` en objetos secundarios y mapas normales. También se revisó que usaran compresión `BC1`/`BC3` o `BC5` según el tipo de mapa y se comprobó el escalado en el modo de vista **Densidad de UV de malla**.

### Geometría y Draw Calls
* Se redujo el porcentaje de triángulos en las mallas más pesadas (plantas, jarrones, lámparas y muebles). En las sillas (`SM_Chair_Dining_02`) hubo que dejar más densidad porque al bajarla demasiado se rompía la rejilla del respaldo y del asiento.
* Se agruparon objetos repetidos mediante instanciación (*Batch*) y se fusionaron algunos elementos cercanos por zonas, sin juntar toda la sala en un solo actor para no perder el *occlusion culling*.

### LODs y Nanite
* Se desactivó **Nanite** en las mallas estáticas de la escena.
* Se generaron entre 3 y 4 niveles de detalle (**LODs**) en los muebles y objetos decorativos principales, ajustando su **Screen Size** para evitar saltos visibles al moverse.

## Capturas

### Antes (`escena-inicial`)
![Escena inicial](<img width="1275" height="742" alt="Captura de pantalla 2026-12-06 183239" src="https://github.com/user-attachments/assets/5921ec05-a751-4f70-862a-f819de302919" />
)

### Después (`main`)
![Escena optimizada](<img width="773" height="450" alt="Captura de pantalla 2026-12-07 232227" src="https://github.com/user-attachments/assets/8e2f62e3-bca5-459c-8d1a-9cc2371d3396" />
)

### Estadísticas finales en VR (`stat unit` y `stat rhi`)
![Métricas stat unit](<img width="789" height="448" alt="Captura de pantalla 2026-12-07 232241" src="https://github.com/user-attachments/assets/90abee7c-6b94-4aec-ae6e-0c0126e87e04" />
)
![Métricas stat rhi](<img width="2559" height="1439" alt="Captura de pantalla 2026-12-07 232301" src="https://github.com/user-attachments/assets/2413f39a-b196-455e-b3f8-528a1a88afde" />
)

## Notas sobre los resultados

Lo que más ha bajado el peso de la escena ha sido recortar los triángulos de las mallas y bajar la resolución de las texturas: las primitivas en pantalla pasan de casi 30 millones a 3,36 millones y la memoria de texturas 2D baja de 428 MB a 149 MB.

Pasar de Lumen y Virtual Shadow Maps a iluminación estática era necesario para que el tiempo de GPU no se disparase en VR, aunque hace que las sombras en rincones oscuros queden más planas y obliga a volver a compilar la luz cada vez que se mueve algo. Por otro lado, los *draw calls* subieron ligeramente (de 832 a 942) al separar materiales y ajustes de instancias entre algunas mallas, pero el ahorro en vértices y VRAM compensa esa subida y mantiene el frame time alrededor de los 20 ms en el simulador.
