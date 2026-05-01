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

Se desarrolló una interfaz gráfica utilizando PySide6, la cual permite al usuario interactuar de forma sencilla con el programa principal desarrollado en C.

La interfaz funciona como una capa visual que recibe entradas del usuario (imágenes, tipo de procesamiento y número de threads) y ejecuta el programa _para_image.exe_ mediante el uso de subprocess.

### Elementos de la interfaz y su función
**Área de carga de imágenes (Drag & Drop)**

Permite arrastrar hasta 10 imágenes en formato .bmp. También incluye un botón para seleccionar archivos manualmente.

Se validan:

* Formato .bmp
* Máximo de 10 imágenes
* Evita duplicados

Acción que detona:
Guarda las rutas de las imágenes que después serán enviadas como argumentos al programa en C.

**Lista de imágenes**

Muestra todas las imágenes seleccionadas, permitiendo verificar rápidamente qué archivos serán procesados.

Acción que detona:
Funciona como la fuente de datos para construir el comando de ejecución.

**Checkboxes de procesamiento**

Opciones disponibles:

* Vertical gris (--vg)
* Vertical color (--vc)
* Horizontal gris (--hg)
* Horizontal color (--hc)
* Desenfoque gris (--bg)
* Desenfoque color (--bc)

Incluye un botón para seleccionar o deseleccionar todas las opciones.

Acción que detona:
Cada opción agrega un flag al comando que se envía al programa en C, definiendo qué transformaciones se aplican.

**Selector de threads**

Se implementó como un menú desplegable con las opciones 6, 12 y 18.

Acción que detona:
Define el número de hilos que usará OpenMP en el programa en C.

**Botón "Procesar"**

Ejecuta el flujo completo del programa.

Acción que detona:
Construye y ejecuta un comando como:

para_image.exe 12 imagen1.bmp imagen2.bmp --vg --bc ...

Este comando se ejecuta usando subprocess.run().

**Área de resultados**

Muestra:

* Archivos generados
* Tiempo de ejecución
* Mensajes del programa

Acción que detona:
Recibe la salida estándar del programa en C y la muestra en la interfaz.

**Ventana "Sobre nosotros"**

Abre una ventana emergente donde se puede mostrar información del equipo.



### Conexión entre la interfaz y el programa en C

La integración se realiza de la siguiente manera:

**1.** El usuario selecciona imágenes y configuraciones.

**2.** La interfaz construye un comando dinámico.

**3.** Se ejecuta el ejecutable en C usando subprocess.

**4.** El programa en C recibe:

*    Rutas de imágenes
*    Flags de procesamiento
*    Número de threads

**5.** Se ejecutan las transformaciones en paralelo con OpenMP.

**6.** La salida del programa regresa a Python.

**7.** Se muestra en la interfaz.

### Flujo completo de ejecución

**1.** El usuario carga imágenes

**2.** Selecciona los tipos de procesamiento

**3.** Elige el número de threads

**4.** Presiona "Procesar"

**5.** Python ejecuta el programa en C

**6.** C procesa las imágenes en paralelo

**7.** Se muestran los resultados en pantalla

### DEMO
[Demo de la interfaz](https://youtu.be/uYrGv_olhn4)


## 9. Trabajo futuro (opcional)

- Probar distintos tamaños de kernel para el desenfoque  
- Evaluar escalabilidad con más imágenes de entrada  
- Implementar una versión con GPU o CUDA  
- Optimizar aún más el acceso a memoria y el manejo de archivos BMP  

---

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
