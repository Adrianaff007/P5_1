# Optimización de Escena en Unreal Engine 5 para Realidad Virtual (Práctica 5)

## 1. Entorno seleccionado

* **Nombre del entorno:** Wabi Sabi Interior
* **Motor y plataforma:** Unreal Engine 5 (OpenXR / Meta XR Simulator)

---

## 2. Tabla comparativa de rendimiento (Antes vs. Después)

Mediciones tomadas en **Previsualización VR** desde el mismo punto de vista inicial utilizando los comandos de consola `stat fps`, `stat unit` y `stat rhi`, junto con la ventana **Estadísticas** (`Primitive Stats` y `Texture Stats`):

| Métrica | Antes (`escena-inicial`) | Después (`main`) | Variación / Notas |
| :--- | :---: | :---: | :--- |
| **FPS** | 50,14 FPS | 46,31 FPS *(50,63 sin `stat rhi`)* | Medido en simulador OpenXR |
| **Tiempo de fotograma (Frame)** | 19,95 ms | 21,60 ms *(19,75 ms sin `stat rhi`)* | Estable en torno a 20 ms |
| **Tiempo de CPU (`Game` / `Draw`)** | *[Anotar valor inicial]* | 20,93 ms (`Game`) / 0,00 ms (`Draw`) | Medido con `stat unit` |
| **Tiempo de GPU (`GPU Time`)** | *[Anotar valor inicial]* | 19,78 ms | Medido con `stat unit` |
| **Draw Calls (`Draws`)** | 832,70 (máx. 837) | 941,97 (máx. 946) | Medido con `stat rhi` |
| **Primitivas renderizadas (`Primitives`)** | 29 733 830 | 3 362 181 | **-88,7 %** de primitivas en escena |
| **Vértices renderizados (`Vertices`)** | 55 019 452 | 4 071 063 | **-92,6 %** de vértices en escena |
| **Triángulos totales (`Sum Tris`)** | 8 101 216 | ~1 000 000 | **-87,6 %** mediante reducción y LODs |
| **Memoria de texturas (`Texture 2D Memory`)** | 428,31 MB (`543 408 KB` en stats) | 149,44 MB | **-64,9 %** de memoria de vídeo en texturas |

---

## 3. Técnicas de optimización aplicadas

### Paso 1 y 2: Iluminación estática (Bakeo con Lightmass)
* Se desactivaron **Lumen** y **Virtual Shadow Maps** en los ajustes del proyecto para eliminar el elevado coste de iluminación global y sombras virtuales en tiempo real en VR.
* Se configuraron las luces principales de la escena (**Directional Light** y luces interiores) en movilidad **Estática / Estacionaria** y se delimitó el área jugable con un **Lightmass Importance Volume** para hornear los rebotes de luz indirecta.

### Paso 3: Optimización de texturas
* Mediante **Herramientas > Auditar > Estadísticas (`Texture Stats`)** se identificaron las texturas de 4K, 2K y dimensiones no potencia de dos (`3000x3000`, `2880x3960`, `1101x1100`) y aquellas sin compresión (`PF B8G8R8A8`).
* Se redujo el **Tamaño máximo de textura** (`Maximum Texture Size`) a `1024` en superficies principales y `512` en objetos secundarios y mapas normales, verificando los formatos de compresión (`BC1/BC3`, `BC5` para normales y `Masks`) y comprobando el equilibrio de escalado en el modo de vista **Densidad de UV de malla**.

### Paso 4: Reducción de draw calls y geometría
* Se redujo el porcentaje de triángulos (`Percent Triangles`) en las mallas estáticas con mayor carga poligonal (plantas, jarrones, lámparas y mobiliario), cuidando mantener suficiente densidad en mallas con geometría fina como la rejilla de las sillas (`SM_Chair_Dining_02`) para evitar deformaciones visuales.
* Se agruparon elementos repetidos mediante instanciación (*Batch / Instancing*) y fusión selectiva por zonas cercanas sin unir toda la habitación en un único actor para conservar el descarte por oclusión (*occlusion culling*).

### Paso 5: Configuración de LODs y desactivación de Nanite
* Se deshabilitó **Nanite** en las mallas estáticas del entorno para garantizar compatibilidad y rendimiento estable en VR.
* Se configuraron múltiples niveles de detalle (**3–4 LODs**) y sus umbrales de **Tamaño de pantalla** (`Screen Size`) en los muebles y elementos decorativos principales.

---

## 4. Comparativa visual (Antes vs. Después)

### Escena inicial (`escena-inicial`)
<img width="2559" height="1439" alt="Captura de pantalla 2026-12-07 143318" src="https://github.com/user-attachments/assets/ac14f5e0-cc08-4e36-8b4b-1e191d53d8b5" />


### Escena optimizada (`main`)
<img width="2559" height="1438" alt="Captura de pantalla 2026-12-07 232545" src="https://github.com/user-attachments/assets/9b778ce2-425d-472c-9d2e-abac533ef6ac" />


### Métricas finales en Previsualización VR (`stat unit` y `stat rhi`)
![Métricas stat unit](capturas/stat_unit.png)
![Métricas stat rhi](capturas/stat_rhi.png)

