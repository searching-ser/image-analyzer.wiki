# Procesamiento Paralelo de Imágenes BMP — OpenMP con Paralelización por Secciones
 
---

## 1. Descripción del problema

Describe brevemente el objetivo del proyecto.

- ¿Qué se está procesando?  
- ¿Qué tipo de operaciones o transformaciones se aplican?  
- ¿Cuál es el enfoque técnico? (ej. paralelización, optimización, etc.)  
- ¿Qué herramientas o tecnologías se usan? (ej. OpenMP, CUDA, multithreading, etc.)

**Descripción:**

> El objetivo del proyecto es procesar tres imágenes BMP de gran tamaño aplicando seis transformaciones distintas sobre cada una. Las operaciones realizadas son inversión vertical en escala de grises, inversión vertical a color, inversión horizontal en escala de grises, inversión horizontal a color, desenfoque a color y desenfoque en escala de grises.  
>  
> El enfoque técnico del proyecto consiste en paralelizar el procesamiento a nivel de tareas usando OpenMP, de manera que cada transformación se ejecute como una sección independiente dentro de una región paralela. En total se generan 18 secciones de trabajo: 6 para la primera imagen, 6 para la segunda y 6 para la tercera.  
>  
> Para evaluar el rendimiento del equipo, se ejecutó el programa con 6, 12 y 18 threads, registrando el tiempo total de ejecución en cada configuración. La implementación fue desarrollada en lenguaje C utilizando OpenMP para la paralelización.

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
| [Nombre]  |                  |           |       |                |            |     |

---

## 4. Resultados experimentales

Tiempo total de ejecución bajo distintas configuraciones.

| Integrante | 6 Threads (s) | 12 Threads (s) | 18 Threads (s) | Mejor configuración | Mejora (%) |
|------------|---------------|----------------|----------------|--------------------|-----------|
| Emiliano   | 0.438000      | 0.396000       | 0.451000       | 12 threads         | 9.59%     |
| [Nombre]   |               |                |                |                    |           |

---

## 5. Análisis por integrante

### Emiliano — Intel(R) Core(TM) i7-14650HX · Windows

Describe el comportamiento observado:

- Distribución de tareas  
- Configuración óptima y por qué  
- Problemas detectados (sobresuscripción, overhead, etc.)  
- Cuellos de botella (CPU, memoria, I/O)  

**Análisis:**

> En el experimento se distribuyeron 18 tareas independientes usando OpenMP, correspondientes a 6 transformaciones por cada una de las 3 imágenes. Esta organización permitió que varias operaciones se ejecutaran simultáneamente, aprovechando la capacidad de paralelización del procesador.  
>  
> La mejor configuración fue la de 12 threads, con un tiempo total de 0.396 segundos. Comparado con la ejecución con 6 threads, se obtuvo una mejora aproximada del 9.59%. Sin embargo, al aumentar a 18 threads el tiempo subió a 0.451 segundos, lo que indica que agregar más threads no siempre mejora el rendimiento.  
>  
> Este comportamiento puede deberse al overhead de la paralelización y a la sobresuscripción parcial de recursos, ya que el manejo de demasiadas secciones simultáneas puede generar competencia por CPU, memoria caché y acceso a disco. Además, el procesamiento de imágenes BMP involucra operaciones intensivas de lectura y escritura, por lo que el I/O también puede convertirse en un cuello de botella.  
>  
> En este caso, 12 threads ofrecieron el mejor balance entre paralelismo y costo de administración de hilos.

---

## 6. Monitoreo del sistema

Incluye evidencia visual del comportamiento del sistema.

### Configuración 1
![Monitoreo Config 1](ruta/a/imagen1.png)

### Configuración 2
![Monitoreo Config 2](ruta/a/imagen2.png)

### Configuración 3
![Monitoreo Config 3](ruta/a/imagen3.png)

---

## 7. Comparativa general

| Integrante | Configuración 1 (s) | Configuración 2 (s) | Configuración 3 (s) | Tendencia |
|------------|-------------------|-------------------|-------------------|-----------|
| Emiliano   | 0.438000 | 0.396000 | 0.451000 | Mejora hasta 12 threads y luego degradación |
| [Nombre]   |                   |                   |                   |           |

**Notas:**
- Se observa una mejora inicial al aumentar de 6 a 12 threads  
- El uso de 18 threads no mejoró el rendimiento y generó mayor tiempo de ejecución  
- Esto sugiere que existe un punto óptimo antes de que el overhead afecte el desempeño  
- Comparar comportamiento entre equipos permitirá identificar si esta tendencia se repite en otras arquitecturas  

---

## 8. Conclusión global

### Hallazgos clave

- La paralelización con OpenMP permitió ejecutar 18 tareas de procesamiento de imágenes de manera concurrente  
- La mejor configuración en el equipo de Emiliano fue 12 threads  
- Aumentar a 18 threads no produjo una mejora adicional y, por el contrario, incrementó el tiempo total  

### Limitaciones identificadas

- Arquitectura del procesador y administración de hilos  
- Overhead de paralelización al incrementar la cantidad de threads  
- Cuellos de botella asociados a acceso a memoria y operaciones de I/O sobre archivos BMP  

### Recomendaciones

- Usar 12 threads como configuración óptima en este equipo  
- Mantener la paralelización por secciones cuando las tareas son independientes  
- Como mejora futura, reducir operaciones de lectura/escritura y optimizar el manejo de memoria  

---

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
