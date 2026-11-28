# Clasificación de retornos BTC con LSTM y ensembles

Experimentos sobre Bitcoin a cinco minutos para comparar decisiones probabilísticas, bandas de retorno y ensembles. Se recuperan las versiones `r_v2`, `r_v3` y `r_v4` de Drive, dando contenido al repositorio que estaba vacío.

**Entrada recomendada:** [r_v4.ipynb](notebooks/r_v4.ipynb). La numeración pertenece a esta línea de experimentos a cinco minutos; es distinta del `r_v1` de alta frecuencia del repositorio [r](https://github.com/Miguithub/r).

## Versiones

| Notebook | Pregunta experimental |
|---|---|
| [r_v2](notebooks/r_v2.ipynb) | Clasificación ordinal de cinco clases con pérdidas, referencias logísticas y Dirichlet |
| [r_v3](notebooks/r_v3.ipynb) | Probabilidades, reglas de decisión y stacking causal |
| [r_v4](notebooks/r_v4.ipynb) | Dirección binaria, movimiento significativo y comparación con tres clases |

## Ejecución y datos

1. Abrir un notebook en Colab, guardar una copia y ejecutar la preparación del entorno.
2. Proporcionar `BS.parquet` y ajustar `CARPETA_BS` y las rutas de salida en el panel de configuración. Ese dataset no está incluido en GitHub.
3. Revisar columnas, target, bandas, calendario, semillas y switches. El código carga columnas proyectadas con PyArrow y prepara ventanas para TensorFlow/Keras.
4. Entrenar y comparar en las particiones de desarrollo. Ejecutar el test sellado sólo después de congelar decisiones.
5. Examinar matrices de confusión, soporte por clase, probabilidades y calibración; no elegir modelos únicamente por accuracy agregada.

El inventario [requirements.txt](requirements.txt) ayuda a preparar el entorno. Para una primera revisión, leer las secciones de configuración y ejecutar las comprobaciones pequeñas antes de la batería completa.

## Evidencia y límites

Los notebooks incluyen bootstrap por bloques, benchmarks y reportes por clase. Las clases de banda neutral y las clases de signo responden preguntas distintas; no combinar sus métricas como si fueran la misma tarea.

Las versiones se publican sin salidas guardadas. Esta actualización verifica el código estáticamente y no aporta un nuevo entrenamiento completo ni una promesa de rentabilidad. Los [hashes y fuentes](docs/source_manifest.json) permiten identificar exactamente qué se importó.

## Verificación de esta publicación

[Informe estático por archivo](docs/validation.json). Valida estructura y sintaxis; no sustituye la ejecución con datos ni la evaluación de los modelos.
