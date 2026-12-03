# Desarrollo de un modelo teórico para estimar el tiempo de entrenamiento de un Transformer y contraste mediante un piloto experimental con una CPU y dos CPU en configuración distribuida

## Autor

Elías Carregal Manzano.

Trabajo Fin de Máster del Máster Universitario en Inteligencia Artificial de la Universidad Internacional de La Rioja (UNIR).

## Objetivo

Desarrollar y evaluar un modelo para estimar el tiempo de entrenamiento de un Transformer de clasificación de textos, considerando su carga computacional, el rendimiento efectivo de las CPU y las comunicaciones entre equipos.

## Contenido del repositorio

### Cuadernos finales

- **Piloto v4:** entrenamiento con una CPU.
- **PC1 5000 v2:** entrenamiento distribuido en el equipo coordinador.
- **PC2 5000 v3:** entrenamiento distribuido en el segundo equipo.

Los nombres de las versiones permiten relacionar los cuadernos con las iteraciones descritas en la memoria del TFM.

### Datos y resultados

- Dataset utilizado por los pilotos.
- Archivo Excel con las mediciones, estimaciones, tablas y gráficas.

### Versiones anteriores

La carpeta `historico` conserva las versiones anteriores:

- `historico/1_cpu`: piloto inicial, v2 y v3.
- `historico/2_cpu`: exploración con Gloo y pilotos PC1 1000 y PC2 1000.

Estas versiones documentan la evolución del desarrollo. Para reproducir la evaluación deben utilizarse los cuadernos finales.

## Entorno de ejecución

### Equipos

| Característica | PC1 | PC2 |
|---|---|---|
| Procesador | Intel Core i7-1255U, 12.ª generación | Intel Core i7-7500U a 2,70 GHz |
| Núcleos | 10 | 2 |
| Procesadores lógicos | 12 | 4 |
| Memoria RAM | 16 GB | 16 GB |
| Hilos configurados para el entrenamiento | 4 | 4 |
| Conexión al router | Wi-Fi de 5 GHz | Ethernet |

El piloto con una CPU se ejecuta en PC1. El piloto distribuido utiliza ambos equipos, con un reparto equitativo del lote.

### Software

Ambos equipos utilizan el mismo entorno:

- Python 3.14.5.
- PyTorch 2.14.1+cpu.
- Cuadernos Jupyter.

Los entrenamientos se ejecutan en CPU. Antes de iniciar los cuadernos deben instalarse las librerías utilizadas en sus celdas de importación.

### Red

Los equipos pertenecen a la misma red local y se conectan mediante un router GPT-2541GNAC.

| Elemento | Dirección IP del piloto |
|---|---|
| PC1 | 192.168.1.63 |
| PC2 | 192.168.1.57 |
| Router | 192.168.1.1 |

Estas direcciones corresponden al entorno experimental. Para ejecutar el piloto en otra red, debe configurarse en ambos cuadernos la dirección del equipo que actúe como PC1 y comprobarse el puerto de comunicación.

## Datos utilizados

El conjunto de datos contiene 5.000 incidencias de texto distribuidas en cinco clases.

Se utiliza una división estratificada del 80 % para entrenamiento y del 20 % para evaluación:

- 4.000 registros de entrenamiento.
- 1.000 registros de evaluación.

La configuración de referencia utiliza dos capas, dimensión de representación de 128, longitud de secuencia de 64 tokens, lote global de 32 registros y dos épocas.

Las rutas de acceso al dataset deben revisarse antes de ejecutar los cuadernos.

## Ejecución con una CPU

1. Descargar el repositorio y disponer del dataset.
2. Instalar las dependencias utilizadas por el cuaderno.
3. Abrir **Piloto v4** en Jupyter.
4. Revisar la ruta del dataset y los parámetros del experimento.
5. Ejecutar las celdas en orden, desde el inicio.

El cuaderno realiza una calibración mediante un Transformer de configuración fija para obtener el rendimiento efectivo de la CPU.

En el análisis final del TFM, los tiempos estimados se recalculan utilizando una tasa común, obtenida como media de las calibraciones. Se conservan los tiempos medidos de los experimentos.

## Ejecución con dos CPU

1. Disponer del dataset y de las dependencias en ambos equipos.
2. Abrir **PC1 5000 v2** en PC1 y **PC2 5000 v3** en PC2.
3. Revisar la dirección del servidor PC1 y el puerto configurado en ambos cuadernos.
4. Comprobar que coinciden los parámetros del modelo y del entrenamiento.
5. Comprobar que el cortafuegos permite la comunicación.
6. Iniciar la ejecución del cuaderno de PC1 y, a continuación, la de PC2.
7. Ejecutar las celdas en el orden previsto y esperar a que ambos equipos completen el entrenamiento.

Con un lote global de 32 registros, cada equipo procesa 16 registros por paso.

### Sincronización

El piloto final utiliza TCPStore de PyTorch:

- PC1 actúa como servidor, coordinador y trabajador, con rango 0.
- PC2 actúa como cliente y trabajador, con rango 1.

En cada paso, PC1 recibe los gradientes de PC2, calcula el promedio con los suyos y devuelve los gradientes promediados. Ambos equipos actualizan sus parámetros mediante el optimizador.

La exploración inicial con Gloo se conserva como antecedente del desarrollo. La evaluación distribuida final utiliza TCPStore.

### Herramientas de comunicación

- **ping:** medición del RTT de referencia.
- **iperf3:** caracterización de la capacidad de transferencia del enlace.
- **NetLimiter:** configuración del límite de transferencia por sentido para la aplicación del piloto.

Las condiciones deben revisarse y documentarse al reproducir las pruebas en otra infraestructura.

## Protocolo experimental

### Una CPU

Se modifica individualmente cada uno de estos parámetros:

- Número de épocas.
- Tamaño del lote.
- Longitud de la secuencia.
- Dimensión del modelo.
- Número de capas.

Se evalúan cinco valores por parámetro, con cinco repeticiones por valor:

**25 configuraciones y 125 pruebas.**

### Dos CPU

Se evalúan once velocidades de comunicación:

**40, 60, 80, 100, 120, 140, 160, 220, 240, 280 y 300 Mbps por sentido.**

Se realizan tres repeticiones por velocidad:

**33 pruebas en total.**

El RTT de referencia utilizado en los cálculos es de **5 ms**.

## Análisis de los resultados

### Desviación porcentual

La desviación del tiempo real respecto al estimado se calcula mediante:

Desviación (%) = 100 × (tiempo real − tiempo estimado) / tiempo estimado

- Un valor positivo indica que el modelo subestima el tiempo.
- Un valor negativo indica que el modelo sobreestima el tiempo.

Se calcula el porcentaje de ejecuciones individuales cuya desviación se encuentra dentro de ±15 %. Este margen se utiliza para describir la precisión observada, sin constituir un criterio de aceptación global del modelo.

### MAPE

El error porcentual absoluto de cada ejecución se calcula respecto al tiempo real:

Error porcentual absoluto (%) = 100 × |tiempo estimado − tiempo real| / tiempo real

El MAPE es la media de estos errores.

Se calcula por parámetro en el escenario local, por velocidad en el distribuido y globalmente para cada escenario.

### Variabilidad

Las tablas resumen incluyen:

- Tiempo real medio.
- Mediana.
- Desviación típica muestral.

Estas medidas se calculan sobre las cinco repeticiones de cada configuración local y las tres repeticiones de cada velocidad distribuida. Se conservan todas las ejecuciones.

### Comunicación y sincronización

Las predicciones del piloto distribuido utilizan K_com = 1.

El cociente entre la sincronización medida y la comunicación teórica se calcula posteriormente como indicador descriptivo. No se utiliza para corregir las predicciones evaluadas.

## Alcance

Los resultados corresponden al Transformer, los equipos y las condiciones de ejecución descritos en el TFM.

La reproducción en otros equipos puede producir tiempos diferentes debido a la capacidad de procesamiento, la configuración del software y las condiciones de comunicación.

Los escenarios que consideran otras capacidades de cómputo, velocidades superiores a 300 Mbps o distintos RTT constituyen aplicaciones teóricas del modelo y requieren contraste experimental.

## Autoría

La autoría del repositorio y del trabajo corresponde a Elías Carregal Manzano.
