# Evaluación de la eficiencia diagnóstica de una CNN para la detección de Helicobacter pylori

Tesis de Ingeniería de Computación y Sistemas — Universidad Privada Antenor Orrego.
Autor: Franco Alessandro León Rojas. Asesor: Ing. Walter Manuel Cueva Chávez.

## Datos

GastroHUN (https://doi.org/10.6084/m9.figshare.27308133), publicado por Bravo et al. (2025) en Scientific Data.
Se usaron 145 pacientes con resultado de biopsia (55 positivos y 90 negativos) y 3 284 imágenes endoscópicas.
El dataset no se incluye en este repositorio por su tamaño; se descarga desde Figshare.

## Método

- Red: ResNet50 preentrenada en ImageNet (PyTorch). Como segunda versión se probó EfficientNet-B0 a 384 px.
- Validación: 5 rondas con partición por paciente (semilla 42). Cada paciente aparece solo en entrenamiento o solo en prueba.
- Umbral de decisión elegido en el conjunto de validación de cada ronda.
- Intervalos de confianza al 95% con el método de Wilson.
- Latencia medida por imagen con `time.perf_counter()`.
- Hardware: GPU NVIDIA Tesla T4 (Google Colab).

## Resultados

### Partición por paciente (resultado principal)

| Modelo | Sensibilidad | Especificidad | Exactitud | AUC | Latencia media |
|---|---|---|---|---|---|
| ResNet50 (224 px) | 58.18% | 53.33% | 55.17% | 0.60 | 7.08 ms |
| EfficientNet-B0 (384 px) | 56.36% | 55.56% | 55.86% | 0.58 | 8.94 ms |

### Partición por imagen (comparación)

En una primera evaluación las imágenes se separaron al azar (entrenamiento 9 560, validación 2 047, prueba 2 051), sin agrupar por paciente. Así, imágenes de un mismo paciente quedaron a la vez en entrenamiento y en prueba (fuga de datos).
Con esa partición, ResNet50 obtuvo una sensibilidad de 84.95%, una especificidad de 89.82%, una exactitud de 88.05% y un AUC de 0.95 (umbral 0.255).

La diferencia con la partición por paciente es de 32.88 puntos de exactitud: la partición por imagen sobreestima el rendimiento real del modelo.

## Contenido del repositorio

- `notebooks/01_particion_por_imagen_evaluacion.ipynb`: evaluación del modelo con partición por imagen (88.05%) y prueba complementaria con aumentación de datos.
- `notebooks/03_ENTRENAR_LABELED.ipynb`: validación cruzada por paciente con ResNet50.
- `notebooks/04_VERSION2.ipynb`: validación cruzada por paciente con EfficientNet-B0.
- `data/cv_resnet50/` y `data/cv_efficientnet_v2/`: rondas (`folds.csv`), predicciones de cada ronda y predicciones por imagen y por paciente.
- `data/evaluacion_interna_predicciones.csv`: predicciones de los 2 051 fotogramas de la partición por imagen.
- `data/`: etiquetas de GastroHUN, manifiesto de particiones y limpieza de pacientes.
- `logs/`: salidas completas de los cuadernos en PDF y `resumen_auditoria.json`.
- `figuras/`: matriz de confusión de la partición por imagen y mapa Grad-CAM.

## Notas

- La ronda 0 de ResNet50 se entrenó en una sesión anterior de Colab, por eso el cuaderno 03 muestra "ronda 0 ya hecha". Sus predicciones están en `data/cv_resnet50/pred_fold0.csv`.
- Los pesos de cada ronda de la validación cruzada no se conservaron (Colab los guardaba en almacenamiento temporal). Las predicciones de todas las rondas están en `data/`.
- Todas las métricas de este README se pueden recalcular a partir de los CSV de `data/`.

## Cómo reproducir

1. Descargar GastroHUN desde Figshare.
2. Instalar las dependencias: `pip install -r requirements.txt`
3. Ejecutar los cuadernos en Google Colab con GPU (Entorno de ejecución → Cambiar tipo de entorno → T4 GPU).

