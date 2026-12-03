## Desarrollo de un modelo teórico para estimar el tiempo de entrenamiento de un Transformer y contraste mediante un piloto experimental con una CPU y dos CPU en configuración distribuida

Modelo teórico y piloto experimental para estimar el tiempo de entrenamiento de un Transformer de clasificación de textos con una CPU y dos CPU en configuración distribuida.

## Autor

Elías Carregal Manzano.

Trabajo Fin de Máster del Máster Universitario en Inteligencia Artificial de la Universidad Internacional de La Rioja (UNIR).

## Objetivo

Desarrollar y evaluar un modelo de estimación que considere la carga computacional del Transformer, el rendimiento efectivo de las CPU y las comunicaciones entre equipos.

## Contenido del repositorio

### Cuadernos finales

- **Piloto v4:** entrenamiento y evaluación temporal con una CPU.
- **PC1 5000 v2:** entrenamiento distribuido en el equipo coordinador.
- **PC2 5000 v3:** entrenamiento distribuido en el segundo equipo.

Los nombres de las versiones permiten relacionar los cuadernos con las iteraciones descritas en la memoria del TFM.

### Datos y resultados

- Dataset utilizado para la clasificación de textos.
- Archivo Excel con las mediciones, estimaciones, tablas y gráficas.

### Versiones anteriores

La carpeta `historico` conserva las versiones previas del desarrollo:

- `historico/1_cpu`: piloto inicial, v2 y v3.
- `historico/2_cpu`: exploración con Gloo y pilotos PC1 1000 y PC2 1000.

Estas versiones documentan la evolución del trabajo. Para reproducir la evaluación deben utilizarse los cuadernos finales.

## Entorno de ejecución

Los pilotos se ejecutan mediante cuadernos Jupyter y utilizan Python y PyTorch para el entrenamiento en CPU.

Antes de ejecutar los cuadernos, deben instalarse sus dependencias y revisarse las rutas de los archivos de datos.

Las versiones exactas de Python y de las librerías se incorporarán a este apartado y al archivo de dependencias del repositorio.

## Ejecución con una CPU

1. Descargar el repositorio y disponer del dataset.
2. Instalar las dependencias utilizadas por el cuaderno.
3. Abrir **Piloto v4** en Jupyter.
4. Revisar la ruta del dataset y los parámetros del experimento.
5. Ejecutar las celdas en orden, desde el inicio.

El cuaderno realiza una calibración para estimar el rendimiento efectivo de la CPU. En el análisis final del TFM se utiliza la media de las calibraciones para recalcular los tiempos estimados con una tasa de procesamiento común.

## Ejecución con dos CPU

Se necesitan dos equipos con conexión de red entre sí.

1. Disponer del dataset y de las dependencias en ambos equipos.
2. Abrir **PC1 5000 v2** en el equipo coordinador y **PC2 5000 v3** en el segundo equipo.
3. Configurar la dirección de PC1 y el puerto de comunicación en ambos cuadernos.
4. Comprobar que coinciden los parámetros del modelo y del entrenamiento.
5. Permitir la comunicación entre los equipos en el cortafuegos.
6. Iniciar la ejecución del cuaderno de PC1 y, a continuación, la de PC2.
7. Ejecutar las celdas en el orden previsto y esperar a que ambos equipos completen el entrenamiento.

### Sincronización

PC1 actúa como coordinador y servidor de TCPStore. PC2 actúa como cliente.

En cada paso, PC1 recibe los gradientes de PC2, calcula el promedio con los suyos y devuelve el resultado. Ambos equipos utilizan los gradientes promediados para actualizar sus parámetros.

La exploración inicial con Gloo se conserva como antecedente. La evaluación distribuida final utiliza TCPStore.

### Condiciones de comunicación

En el piloto se utiliza:

- **iperf3:** caracterización de la capacidad de transferencia del enlace.
- **NetLimiter:** configuración del límite de transferencia por sentido.
- **ping:** medición del RTT de referencia.

Estas herramientas permiten reproducir las condiciones de comunicación estudiadas, dentro de las posibilidades de cada infraestructura.

## Protocolo experimental

### Una CPU

Se varían individualmente cinco parámetros:

- Número de épocas.
- Tamaño del lote.
- Longitud de la secuencia.
- Dimensión del modelo.
- Número de capas.

Se evalúan cinco valores por parámetro y cinco repeticiones por valor: **25 configuraciones y 125 pruebas**.

### Dos CPU

Se evalúan **once velocidades entre 40 y 300 Mbps por sentido**, con tres repeticiones por velocidad: **33 pruebas**.

Se adopta un RTT de referencia de **5 ms**.

## Análisis de los resultados

La desviación porcentual respecto al tiempo estimado se calcula mediante:

Desviación (%) = 100 × (tiempo real − tiempo estimado) / tiempo estimado

Una desviación positiva indica que el tiempo real supera al estimado. Una desviación negativa indica que el tiempo real es inferior.

El MAPE se obtiene como la media de los errores porcentuales absolutos:

Error porcentual absoluto (%) = 100 × |tiempo estimado − tiempo real| / tiempo real

El MAPE y el porcentaje de pruebas dentro de ±15 % se calculan sobre las ejecuciones individuales.

Las tablas resumen presentan los tiempos medios, la mediana y la desviación típica de las repeticiones de cada configuración o velocidad.

## Alcance de los resultados

La evaluación corresponde al Transformer, los equipos y las condiciones descritas en el TFM. Los tiempos pueden variar en otras infraestructuras.

Los escenarios que consideran capacidades o condiciones de comunicación fuera del intervalo experimental son aplicaciones teóricas del modelo.

## Autoría

La autoría del repositorio y del trabajo corresponde a Elías Carregal Manzano.
