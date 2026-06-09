# Procesamiento Paralelo de Imágenes BMP — OpenMP con Paralelización por Secciones
 
---

## 1. Descripción del problema

El objetivo del proyecto es procesar tres imágenes BMP de gran tamaño aplicando seis transformaciones distintas sobre cada una. Las operaciones realizadas son inversión vertical en escala de grises, inversión vertical a color, inversión horizontal en escala de grises, inversión horizontal a color, desenfoque a color y desenfoque en escala de grises.  
 
El enfoque técnico del proyecto consiste en paralelizar el procesamiento a nivel de tareas usando OpenMP, de manera que cada transformación se ejecute como una sección independiente dentro de una región paralela. En total se generan 18 secciones de trabajo: 6 para la primera imagen, 6 para la segunda y 6 para la tercera.  

Para evaluar el rendimiento del equipo, se ejecutó el programa con 6, 12 y 18 threads, registrando el tiempo total de ejecución en cada configuración. La implementación fue desarrollada en lenguaje C utilizando OpenMP para la paralelización.

---

## 2. Configuración del experimento

### Datos de entrada

- Tipo de datos: Imágenes digitales  
- Tamaño: Imágenes de gran formato, mayores a 2000 x 2000 píxeles  
- Formato: `.bmp`  
- Cantidad de instancias: 3 imágenes  

### Operaciones realizadas

Lista de tareas o procesos:

- Inversión de imagen vertical en escala de grises  
- Inversión de imagen vertical a color  
- Inversión de imagen horizontal en escala de grises  
- Inversión de imagen horizontal a color  
- Desenfoque con kernel definido a color  
- Desenfoque con kernel definido en escala de grises  

### Estrategia de paralelización

- Tipo: Paralelización por tareas  
- Número total de tareas: 18  
- Distribución de tareas: 6 tareas para la imagen 1, 6 tareas para la imagen 2 y 6 tareas para la imagen 3  
- Herramientas/pragmas usados: `OpenMP`, `#pragma omp parallel`, `#pragma omp sections`, `#pragma omp section`  

---

## 3. Especificaciones de los equipos

| Integrante | Sistema Operativo | Procesador | Cores | Threads Físicos | Frecuencia | RAM |
|-----------|------------------|-----------|-------|----------------|------------|-----|
| Emiliano  | Windows | Intel(R) Core(TM) i7-14650HX | 16 | 24 | 2.88 GHz | 32 GB |
| Diego  | Windows      |11th Gen Intel(R) Core i5-11400F  |  6     |     12           |  2.60GHz          |  32 GB   |
| Sergio | macOS 26.4.1 | Apple M1 | 8 | 8 | Hasta 3.2 GHz aprox. | 8 GB |


---

## 4. Resultados experimentales

Tiempo total de ejecución bajo distintas configuraciones.

| Integrante | 6 Threads (s) | 12 Threads (s) | 18 Threads (s) | Mejor configuración | Mejora (%) |
|------------|---------------|----------------|----------------|--------------------|-----------|
| Emiliano   | 0.426000      | 0.391000       | 0.384000       | 18 threads         | 9.86%     |
| Diego      | 2.632000    |     2.801000            |  0.772000   |         18 threads             |   70.67%         |
| Sergio.    | 0.667509      | 0.557168       | 0.554302       | 18 threads         | 16.96%    |

---

## 5. Análisis por integrante

### Emiliano — Intel(R) Core(TM) i7-14650HX · Windows

Describe el comportamiento observado:

- Distribución de tareas  
- Configuración óptima y por qué  
- Problemas detectados (sobresuscripción, overhead, etc.)  
- Cuellos de botella (CPU, memoria, I/O)  

**Análisis:**

En el experimento se distribuyeron 18 tareas independientes usando OpenMP, correspondientes a 6 transformaciones por cada una de las 3 imágenes. Esta organización permitió que varias operaciones se ejecutaran simultáneamente, aprovechando la capacidad de paralelización del procesador.  
 
La mejor configuración fue la de 18 threads, con un tiempo total de 0.384 segundos. Comparado con la ejecución con 6 threads, se obtuvo una mejora aproximada del 9.86%. También se observó una mejora intermedia con 12 threads, alcanzando 0.391 segundos.  

Esto indica que, en este equipo, aumentar el número de threads sí mejoró el rendimiento del procesamiento paralelo. Dado que se ejecutan 18 secciones independientes, una configuración de 18 threads permite distribuir mejor la carga de trabajo y aprovechar más los recursos disponibles del procesador.  

Aun así, el rendimiento no depende únicamente de la CPU; también influyen el acceso a memoria y las operaciones de lectura y escritura de archivos BMP. Sin embargo, en estas pruebas, el equipo mostró un comportamiento estable y una mejora progresiva al incrementar el número de threads.

### Sergio — Apple M1 · macOS

En el experimento se ejecutaron 18 tareas independientes con OpenMP, correspondientes a 6 transformaciones aplicadas a 3 imágenes. Esto permitió aprovechar el paralelismo del procesador Apple M1.

La mejor configuración fue la de 18 threads, con un tiempo de 0.554302 segundos y una mejora aproximada del 16.96% respecto a 6 threads. Sin embargo, la diferencia entre 12 y 18 threads fue mínima, por lo que el rendimiento prácticamente se estabilizó.

Esto indica que, aunque usar más threads mejora el tiempo de ejecución, después de cierto punto el beneficio disminuye. En el Apple M1, que tiene 8 núcleos físicos, usar 12 o 18 threads puede generar overhead y sobresuscripción.

En general, 18 threads obtuvo el mejor tiempo, pero 12 threads ofrece un rendimiento casi igual y puede considerarse una configuración más equilibrada.

### Diego — Intel Core i5-11400F · Windows

En las pruebas se ejecutaron 18 tareas correspondientes a distintas transformaciones de imágenes. La mejor configuración fue con 18 threads, alcanzando un tiempo de 0.772 segundos y una mejora del 70.67% respecto a 6 threads.

Sin embargo, los resultados no mostraron un comportamiento completamente consistente. Por ejemplo la ejecución con 12 threads (2.801 s) fue más lenta que con 6 threads, y en pruebas repetidas se observaron variaciones importantes en los tiempos (desde ~20 s hasta ~1 s bajo las mismas condiciones).

Configuración y comportamiento

Aunque el uso de más threads mejoró el rendimiento en el mejor caso, el comportamiento no fue progresivo. Esto sugiere que el desempeño está influenciado no solo por el número de threads, sino también por otros factores del sistema.

Factores que influyen
I/O (lectura/escritura de imágenes): afecta significativamente los tiempos, especialmente dependiendo del uso de caché.
Uso de CPU: no se alcanzó ni cerca del 100%, lo que indica que no todo el tiempo se aprovechan completamente los recursos.
Variabilidad del sistema: A pesar de que se controló esta variable de la mejor manera posible, aún existen muchos procesos en segundo plano en el sistema operativo que pueden impactar los resultados.



Y para concluir, los resultados muestran que aumentar el número de threads puede mejorar el rendimiento, pero no de forma uniforme. También evidencian que el desempeño del programa depende tanto del hardware como de factores del sistema, como el manejo de memoria y operaciones de entrada/salida.

En este caso, la variabilidad observada resalta la importancia de considerar múltiples ejecuciones y analizar el comportamiento más allá de un solo resultado.

---

## 6. Monitoreo del sistema

Incluye evidencia visual del comportamiento del sistema.

### Configuración 1
<img width="562" height="966" alt="image" src="https://github.com/user-attachments/assets/3ade4bd6-4ca1-408d-866a-9b2d14eb9b81" />

### Configuración 2
<img width="582" height="604" alt="image" src="https://github.com/user-attachments/assets/5901fd88-f199-49e3-a69c-7435da894bdc" />

### Configuración 3
<img width="570" height="881" alt="image" src="https://github.com/user-attachments/assets/3782aaec-8d8f-4c89-ac5e-aef009cb96a1" />


### Sergio — Apple M1 · macOS
Durante la prueba, Activity Monitor mostró la información del proceso de forma inconsistente. Esto probablemente se debe a que el programa tiene un tiempo de ejecución muy corto, por lo que el proceso termina antes de que Activity Monitor pueda actualizar y mostrar todos los datos de rendimiento.

Solo fue posible capturar evidencia completa en una ejecución con 6 threads.
<img width="883" height="607" alt="Screenshot 2026-04-24 at 6 56 35 p m" src="https://github.com/user-attachments/assets/eb3f130a-12b1-4eea-8ed1-e4a8dd3986fc" />

### Diego — Intel Core i5-11400F · Windows

### Configuración 1
<img width="572" height="656" alt="configuracion1" src="https://github.com/user-attachments/assets/49a93a78-379e-48ae-96c3-8e0fc691f8a6" />


### Configuración 2
<img width="577" height="664" alt="Configuracion2" src="https://github.com/user-attachments/assets/e5e858ab-050c-494c-ac44-54200a5b1ad1" />

### Configuración 3
<img width="566" height="663" alt="configuracion3" src="https://github.com/user-attachments/assets/7bc78bc0-7a3f-465b-9ae9-47f7453af1f9" />

---

## 7. Comparativa general

| Integrante | Configuración 1 (s) | Configuración 2 (s) | Configuración 3 (s) | Tendencia |
|------------|-------------------|-------------------|-------------------|-----------|
| Emiliano   | 0.426000 | 0.391000 | 0.384000 | Mejora progresiva al aumentar threads |
| Sergio     | 0.667509 | 0.557168 | 0.554302 | Mejora notable de 6 a 12 threads y se estabiliza en 18 threads |
| Diego | 2.632000    |2.801000| 0.772000 |Comportamiento irregular, con bajo rendimiento inicial y mejora significativa únicamente al usar 18 threads|
<img width="640" height="480" alt="grafica_configuraciones" src="https://github.com/user-attachments/assets/8babc442-62cb-42f6-b186-24f362b31a51" />


**Notas:**
- Se observa una mejora continua al aumentar de 6 a 12 threads y de 12 a 18 threads  
- La mejor configuración fue 18 threads  
- Esto sugiere que el equipo pudo aprovechar adecuadamente la carga paralela de 18 secciones  
- Comparar comportamiento entre equipos permitirá identificar si esta tendencia se repite en otras arquitecturas  

---


## 8. Conclusión global

### Hallazgos clave

- La paralelización con OpenMP permitió ejecutar 18 tareas de procesamiento de imágenes de manera concurrente  
- La mejor configuración en el equipo de Emiliano fue 18 threads  
- El rendimiento mejoró progresivamente al aumentar el número de threads  

### Limitaciones identificadas

- Arquitectura del procesador y administración de hilos  
- Overhead de paralelización  
- Cuellos de botella asociados a acceso a memoria y operaciones de I/O sobre archivos BMP  

### Recomendaciones

- Usar 18 threads como configuración óptima en este equipo  
- Mantener la paralelización por secciones cuando las tareas son independientes  
- Como mejora futura, reducir operaciones de lectura/escritura y optimizar el manejo de memoria  

---

### Documentación de la Interfaz y su Integración
**Descripción general**

# Conexión entre la UI y el procesamiento de imágenes

## Resumen general

En el branch actual, la interfaz gráfica sí está conectada con el procesamiento de imágenes. La arquitectura está dividida en dos partes:

- **Frontend / UI:** implementado en Python con `PySide6`
- **Backend de procesamiento:** implementado en C con `OpenMP`

La interfaz gráfica no procesa imágenes directamente. Su trabajo es:

1. Permitir al usuario seleccionar o arrastrar imágenes BMP
2. Permitir seleccionar uno o varios tipos de procesamiento
3. Permitir seleccionar el número de threads
4. Construir un comando de ejecución
5. Ejecutar el programa `para_image.exe`
6. Mostrar en pantalla la salida del backend

---

## 1. Dónde está implementada la UI

La interfaz está implementada en:

- [main.py](C:/Users/EMIS4/OneDrive/Escritorio/ClaseRedes/SisDis/main.py)

La dependencia usada para la GUI está declarada en:

- [requirements.txt](C:/Users/EMIS4/OneDrive/Escritorio/ClaseRedes/SisDis/requirements.txt)

Framework usado:

- `PySide6`

Elementos principales de la interfaz:

- `QListWidget` para la lista de imágenes
- `DropListWidget` para soportar drag & drop
- `QCheckBox` para activar procesamientos
- `QComboBox` para elegir threads
- `QTextEdit` para mostrar resultados

---

## 2. Cómo se conecta la UI con el backend

La conexión entre la UI y el backend ocurre en la función:

- `run_program()` en [main.py](C:/Users/EMIS4/OneDrive/Escritorio/ClaseRedes/SisDis/main.py)

Cuando el usuario presiona el botón **Procesar**, la UI:

1. Verifica que haya imágenes seleccionadas
2. Busca el ejecutable `para_image.exe`
3. Construye un comando de consola
4. Ejecuta ese comando con `subprocess.run(...)`
5. Captura `stdout` y `stderr`
6. Muestra la salida en la caja de resultados

La llamada al backend se hace con:

```python
result = subprocess.run(cmd, capture_output=True, text=True)
```

Esto significa que la interfaz gráfica usa el ejecutable en C como un proceso externo.

---

## 3. Qué parámetros manda la UI

La UI construye un comando con esta forma general:

```text
para_image.exe <threads> <img1> <img2> ... <imgN> [flags]
```

### Construcción del comando

Primero agrega el ejecutable y el número de threads:

```python
cmd = [str(executable), self.thread_selector.currentText()]
```

Después agrega todas las imágenes seleccionadas:

```python
for i in range(self.list_widget.count()):
    cmd.append(self.list_widget.item(i).text())
```

Finalmente agrega flags según los checkboxes marcados:

```python
if self.cb_vg.isChecked(): cmd.append("--vg")
if self.cb_vc.isChecked(): cmd.append("--vc")
if self.cb_hg.isChecked(): cmd.append("--hg")
if self.cb_hc.isChecked(): cmd.append("--hc")
if self.cb_bg.isChecked(): cmd.append("--bg")
if self.cb_bc.isChecked(): cmd.append("--bc")
```

---

## 4. Significado de los flags enviados

Cada checkbox de la UI corresponde a un flag que se manda al backend:

- `--vg` = Vertical Gris
- `--vc` = Vertical Color
- `--hg` = Horizontal Gris
- `--hc` = Horizontal Color
- `--bg` = Blur Gris
- `--bc` = Blur Color

Estos flags son interpretados en:

- [para_image.c](C:/Users/EMIS4/OneDrive/Escritorio/ClaseRedes/SisDis/para_image.c)


### Tabla de relación UI → flag → backend

| Procesamiento visible en la UI | Checkbox en `main.py` | Flag enviado por la UI | Variable interna en `para_image.c` | Función ejecutada en C | Sufijo de salida |
|---|---|---|---|---|---|
| Vertical Gris | `self.cb_vg` | `--vg` | `do_vg` | `inv_img(mask, path)` | `_vg` |
| Vertical Color | `self.cb_vc` | `--vc` | `do_vc` | `inv_img_color(mask, path)` | `_vc` |
| Horizontal Gris | `self.cb_hg` | `--hg` | `do_hg` | `inv_img_grey_horizontal(mask, path)` | `_hg` |
| Horizontal Color | `self.cb_hc` | `--hc` | `do_hc` | `inv_img_color_horizontal(mask, path)` | `_hc` |
| Blur Gris | `self.cb_bg` | `--bg` | `do_bg` | `desenfoque_grey(path, mask, 27)` | `_bg` |
| Blur Color | `self.cb_bc` | `--bc` | `do_bc` | `desenfoque(path, mask, 27)` | `_bc` |

---

## 5. Ejemplo del comando que arma la UI

Si el usuario selecciona:

- `12` threads
- `prueba1.bmp`
- `prueba2.bmp`
- procesamientos: Vertical Gris y Blur Color

Entonces la UI arma un comando equivalente a:

```text
para_image.exe 12 C:\ruta\prueba1.bmp C:\ruta\prueba2.bmp --vg --bc
```

---

## 6. Cómo interpreta el backend esos parámetros

El backend está implementado en:

- [para_image.c](C:/Users/EMIS4/OneDrive/Escritorio/ClaseRedes/SisDis/para_image.c)

### Paso 1: leer el número de threads

El primer argumento (`argv[1]`) se interpreta como número de threads:

```c
int num_threads = atoi(argv[1]);
```

### Paso 2: inicializar banderas internas

Se inicializan seis variables booleanas:

```c
int do_vg = 0;
int do_vc = 0;
int do_hg = 0;
int do_hc = 0;
int do_bg = 0;
int do_bc = 0;
```

### Paso 3: detectar flags seleccionados

El backend recorre los argumentos desde `argv[2]`:

```c
for (int i = 2; i < argc; i++) {
    if (strcmp(argv[i], "--vg") == 0) do_vg = 1;
    if (strcmp(argv[i], "--vc") == 0) do_vc = 1;
    if (strcmp(argv[i], "--hg") == 0) do_hg = 1;
    if (strcmp(argv[i], "--hc") == 0) do_hc = 1;
    if (strcmp(argv[i], "--bg") == 0) do_bg = 1;
    if (strcmp(argv[i], "--bc") == 0) do_bc = 1;
}
```

### Paso 4: comportamiento si no se selecciona nada

Si el usuario no marca ningún checkbox, el backend activa automáticamente todos los procesamientos:

```c
if (!do_vg && !do_vc && !do_hg && !do_hc && !do_bg && !do_bc) {
    do_vg = do_vc = do_hg = do_hc = do_bg = do_bc = 1;
}
```

Eso significa:

- si no eliges nada en la UI, el backend aplica las **6 transformaciones**

---

## 7. Qué pasa cuando se eligen 2, 3, 4 o más procesamientos

La lógica del backend es acumulativa.

### Si se eligen 2 procesamientos

Ejemplo:

- `--vg`
- `--bc`

Entonces, para cada imagen seleccionada, el programa ejecuta:

- inversión vertical en gris
- blur color

### Si se eligen 3 procesamientos

Ejemplo:

- `--vg`
- `--hc`
- `--bg`

Entonces, para cada imagen, se ejecutan solo esas tres transformaciones.

### Si se eligen 4 procesamientos

Ejemplo:

- `--vc`
- `--hg`
- `--hc`
- `--bc`

Entonces, para cada imagen, se ejecutan únicamente esos cuatro procesos.

### Si se eligen 5 o 6

Se aplican exactamente los que estén activos.

### Si no se elige ninguno

Se ejecutan automáticamente los 6 procesamientos.

---

## 8. Cómo distingue el backend entre imágenes y flags

Todos los argumentos llegan en una sola lista.

El backend distingue imágenes de flags con esta condición:

```c
if (argv[i][0] == '-') continue;
```

Eso significa:

- si el argumento empieza con `-`, se trata como flag
- si no empieza con `-`, se trata como ruta de imagen

Gracias a eso, la línea de comando puede mezclar:

- rutas de imágenes
- flags de procesamiento

en la misma ejecución.

---

## 9. Cómo se paraleliza el procesamiento

Una vez interpretados los argumentos, el backend configura OpenMP:

```c
omp_set_num_threads(num_threads);
```

Y luego usa:

```c
#pragma omp parallel for
for (int i = 2; i < argc; i++) {
```

Dentro del `for`, si el argumento es un flag, se salta.

En la práctica, esto significa que la paralelización principal se hace **por imagen**:

- cada iteración válida del `for` representa una imagen
- cada hilo puede tomar distintas imágenes
- sobre cada imagen se aplican las transformaciones seleccionadas

Es decir, el paralelismo actual está planteado sobre el conjunto de imágenes y no como paralelismo interno por filtro.

---

## 10. Cómo se nombran los archivos de salida

El backend toma el nombre base del archivo con:

- `get_base_name()` en [para_image.c](C:/Users/EMIS4/OneDrive/Escritorio/ClaseRedes/SisDis/para_image.c)

Por ejemplo:

- entrada: `C:\imagenes\prueba1.bmp`
- nombre base: `prueba1`

Luego agrega el sufijo del procesamiento:

- `prueba1_vg.bmp`
- `prueba1_vc.bmp`
- `prueba1_hg.bmp`
- `prueba1_hc.bmp`
- `prueba1_bg.bmp`
- `prueba1_bc.bmp`

Los archivos se escriben mediante las funciones de:

- [selec_proc.c](C:/Users/EMIS4/OneDrive/Escritorio/ClaseRedes/SisDis/selec_proc.c)

y se guardan en la carpeta:

```text
img/
```

---

## 11. Flujo completo UI → backend

El flujo completo del sistema es:

1. El usuario arrastra o selecciona imágenes BMP en la UI
2. La UI guarda esas rutas en el `QListWidget`
3. El usuario marca uno o varios checkboxes de procesamiento
4. El usuario elige el número de threads
5. La UI arma un comando con:
   - `para_image.exe`
   - número de threads
   - rutas de imágenes
   - flags seleccionados
6. La UI ejecuta el comando con `subprocess.run(...)`
7. El backend en C interpreta los argumentos
8. El backend aplica los filtros correspondientes
9. Las imágenes de salida se guardan en `img/`
10. La salida del programa se muestra en la caja de resultados de la UI

---

## 12. Resumen corto

La interfaz gráfica en Python funciona como frontend del ejecutable `para_image.exe`. La UI no procesa imágenes directamente; solo construye y ejecuta un comando del sistema con el número de threads, la lista de imágenes seleccionadas y los flags que representan los filtros elegidos por el usuario. El backend en C recibe esos parámetros, activa internamente los procesamientos solicitados y los aplica sobre cada imagen usando OpenMP para paralelizar el trabajo. Si el usuario no selecciona ningún procesamiento, el backend aplica automáticamente las seis transformaciones disponibles.


### DEMO
[Demo de la interfaz](https://youtu.be/uYrGv_olhn4)


## 9. Trabajo futuro (opcional)

- Probar distintos tamaños de kernel para el desenfoque  
- Evaluar escalabilidad con más imágenes de entrada  
- Implementar una versión con GPU o CUDA  
- Optimizar aún más el acceso a memoria y el manejo de archivos BMP  

---

### Comparación de Rendimiento y Costos: Sistema Distribuido vs AWS vs Hardware Dedicado
### Rendimiento del Sistema Distribuido

El sistema desarrollado implementa un modelo híbrido de paralelización utilizando MPI para la distribución de imágenes entre nodos y OpenMP para el procesamiento concurrente dentro de cada nodo.

Las operaciones aplicadas a cada imagen incluyen:

* Conversión a escala de grises.
* Espejo horizontal a color.
* Espejo vertical a color.
* Espejo horizontal en escala de grises.
* Espejo vertical en escala de grises.
* Desenfoque en escala de grises.
* Desenfoque a color.

## Métricas de procesamiento

| Métrica                   | Valor     |
|---------------------------|-----------|
| Número de imágenes procesadas | 150        |
| Tiempo total de ejecución      | 73 s |
| Píxeles totales procesados| 4.20 × 10⁹ px|
| Píxeles por segundo  (Rendimiento)     | 5.71 × 10⁷ px/s |



## Comparación de Costos con AWS

Para realizar una comparación equivalente en la nube, se seleccionó una configuración basada en instancias Amazon EC2 con características similares a las máquinas virtuales utilizadas durante las pruebas.

# Configuración AWS
* Servicio: Amazon EC2
* Tipo de instancia: c6i.xlarge
* vCPU: 4
* Memoria: 8 GiB
* Sistema operativo: Linux
* Número de instancias: 3
* Modelo de pago: On-Demand

# Uso considerado
* 8 horas por día
* 5 días por semana
* 24% de utilización mensual

## Costos estimados

| Concepto                   | Valor        |
|-----------------------------|--------------|
| Costo por hora por instancia| 0.2125 USD   |
| Número de instancias        | 3            |
| Horas mensuales             | 175.2        |
| Costo mensual estimado      | 111.69 USD   |
| Costo anual estimado        | 1,340.28 USD |


# Comparación con Hardware Dedicado

Se consideraron las siguientes alternativas comerciales para ejecutar el mismo sistema de procesamiento de imágenes.


| Equipo                                                      | Precio (MXN) |
|-------------------------------------------------------------|--------------|
| Lenovo ThinkStation P3 Tiny (Intel Core i7-14700, 16 GB RAM)| $32,689      |
| Lanix Titan Mini (Intel Core i3-1215U, 16 GB RAM)           | $9,709       |
| Xtreme PC Gaming (AMD Ryzen 5 8500G, 16 GB RAM)             | $15,079      |


## Estimación de Rendimiento

Debido a que el código del proyecto no fue ejecutado directamente sobre las plataformas analizadas, no es posible determinar experimentalmente su rendimiento real en píxeles por segundo. Por esta razón, se realizó una estimación teórica tomando como referencia la capacidad de paralelización disponible en cada sistema.

El sistema distribuido utilizado durante las pruebas está compuesto por:

* 3 máquinas virtuales.
* 4 vCPU por máquina virtual.
* 8 GB de memoria RAM por máquina virtual.
* Total aproximado de procesamiento paralelo: 12 vCPU.

Tomando este sistema como referencia (100% de rendimiento), se comparó la cantidad de núcleos e hilos disponibles en cada plataforma candidata.

## Comparación Teórica de Rendimiento

| Plataforma                | Hilos aproximados | Rendimiento relativo estimado | Rendimiento estimado |
|---------------------------|-------------------|-------------------------------|----------------------|
| Sistema distribuido actual| 12                | 100%                          |    5.71 × 10⁷ px/s   |
| Intel Core i3-1215U       | 8                 | ~67%                          |    3.83 × 10⁷ px/s   |
| AMD Ryzen 5 8500G         | 12                | ~100%                         |    5.71 × 10⁷ px/s   |
| Intel Core i7-14700       | 28                | ~233%                         |    1.33 × 10⁸ px/s   |


Interpretación de los Resultados

Según esta aproximación, el procesador Intel Core i3-1215U ofrecería aproximadamente dos terceras partes del rendimiento del sistema distribuido utilizado durante las pruebas.

El AMD Ryzen 5 8500G posee una capacidad de paralelización similar al conjunto de máquinas virtuales utilizadas en el proyecto, por lo que se espera un rendimiento comparable en cargas de trabajo altamente paralelizables.

Por su parte, el Intel Core i7-14700 dispone de una cantidad significativamente mayor de núcleos e hilos de ejecución, por lo que teóricamente podría superar el rendimiento del sistema distribuido utilizado como referencia.


# Interpretación de la Relación Rendimiento/Costo

Para complementar la comparación, se calculó una relación aproximada de rendimiento/costo utilizando los píxeles por segundo estimados de cada plataforma divididos entre su precio de adquisición.

| Plataforma                  | Rendimiento/Costo (pix/s por MXN) |
|-----------------------------|-----------------------------------|
| Lenovo ThinkStation P3 Tiny | ~4,068                            |
| Lanix Titan Mini            | ~3,945                            |
| AMD Ryzen 5 8500G           | ~3,787                            |


Los resultados muestran que la Lenovo ThinkStation P3 Tiny ofrece la mejor relación rendimiento/costo, ya que su mayor capacidad de procesamiento compensa el precio más elevado. La Lanix Titan Mini presenta una relación rendimiento/costo competitiva gracias a su bajo costo inicial, mientras que la AMD Ryzen 5 8500G ofrece un equilibrio entre desempeño y precio.

Cabe señalar que estos valores corresponden a estimaciones teóricas basadas en la capacidad de paralelización de cada equipo y no sustituyen mediciones experimentales reales.

# Tiempo de Recuperación Frente a AWS

Considerando un costo anual estimado de AWS de 1,340.28 USD (aproximadamente $25,465 MXN anuales), se estimó el tiempo necesario para que el gasto acumulado en la nube alcance el costo de compra de cada equipo.


| Plataforma                | Precio (MXN) | Recuperación frente a AWS |
|---------------------------|--------------|---------------------------|
| Lanix Titan Mini          | $9,709       | ~4.6 meses                |
| AMD Ryzen 5 8500G         | $15,079      | ~7.1 meses                |
| Lenovo ThinkStation P3 Tiny| $32,689     | ~15.4 meses               |


Estos resultados sugieren que, para cargas de trabajo continuas y predecibles, la adquisición de hardware propio puede resultar más rentable que utilizar recursos equivalentes en AWS durante periodos prolongados. Sin embargo, AWS sigue ofreciendo ventajas importantes en términos de escalabilidad, flexibilidad y facilidad de administración, especialmente cuando la demanda de procesamiento es variable o temporal.


# Limitaciones de la Estimación

Es importante destacar que estos porcentajes representan únicamente una aproximación teórica y no deben interpretarse como mediciones reales de rendimiento.

El rendimiento efectivo de una aplicación paralela depende de múltiples factores adicionales, entre ellos:

* Frecuencia de operación del procesador.
* Arquitectura interna y generación del CPU.
* Instrucciones SIMD disponibles (AVX, AVX2, AVX-512, entre otras).
* Cantidad y velocidad de memoria RAM.
* Tamaño y organización de cachés L1, L2 y L3.
* Velocidad de lectura y escritura del almacenamiento.
* Eficiencia de la implementación OpenMP.
* Sobrecarga de comunicación MPI.
* Costos de sincronización entre procesos e hilos.
* Eficiencia de distribución de carga.
* Sistema operativo utilizado.
* Presencia o ausencia de virtualización.

Asimismo, el sistema distribuido implementado introduce costos de comunicación entre nodos mediante MPI, mientras que una estación de trabajo única ejecuta todas las tareas localmente. Dependiendo del tamaño de las imágenes y de la cantidad de datos intercambiados, esta diferencia puede beneficiar o perjudicar a cualquiera de las plataformas analizadas.

Por lo tanto, los porcentajes mostrados deben considerarse únicamente como una referencia comparativa basada en la capacidad de paralelización disponible y no como una predicción exacta del rendimiento real. La única forma de obtener valores precisos sería ejecutar el mismo conjunto de pruebas sobre cada una de las plataformas bajo condiciones controladas

## Notas para reutilización

- Sustituir “configuración” por lo que aplique (threads, bloques, workers, etc.)  
- Adaptable a:
  - Machine Learning  
  - Benchmarks de APIs  
  - Sistemas distribuidos  
  - Procesamiento multimedia  
  - Simulaciones  

---

## Referencias (opcional)

- OpenMP API Specification  
- Documentación de procesamiento de imágenes BMP en C  

---
