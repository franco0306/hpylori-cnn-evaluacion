# Evaluación de la eficiencia diagnóstica de una CNN para la detección de Helicobacter pylori

Tesis de Ingeniería de Computación y Sistemas — Universidad Privada Antenor Orrego.

- **Autor:** Franco Alessandro León Rojas
- **Asesor:** Ing. Walter Manuel Cueva Chávez

## Datos

GastroHUN (https://doi.org/10.6084/m9.figshare.27308133): 145 pacientes con biopsia (55 positivos, 90 negativos), 3 284 imágenes.

## Método

- ResNet50 preentrenada en ImageNet.
- Validación cruzada de 5 rondas por paciente (semilla 42).
- Umbral elegido en validación.
- GPU NVIDIA Tesla T4 (Google Colab), PyTorch.

## Resultados por paciente

| Modelo | Sensibilidad | Especificidad | Exactitud | AUC | Latencia media |
|---|---|---|---|---|---|
| ResNet50 | 58.18% | 53.33% | 55.17% | 0.60 | 7.08 ms por imagen |
| EfficientNet-B0, 384 px (versión 2) | 56.36% | 55.56% | 55.86% | 0.58 | 8.94 ms |

## Evaluación con partición por imagen

Con la partición por imagen, la exactitud fue de 88.05%. Esta partición sobreestimó la exactitud en 32.88 puntos respecto a la validación por paciente.

## Contenido

- `notebooks/03_ENTRENAR_LABELED.ipynb`: ResNet50.
- `notebooks/04_VERSION2.ipynb`: EfficientNet-B0.
- `data/`: predicciones y particiones.
- `logs/`: salidas completas en PDF.
- `figuras/`: matriz de confusión y Grad-CAM.

## Nota sobre la ronda 0 de ResNet50

La ronda 0 de ResNet50 se entrenó en una sesión anterior de Colab, por eso el cuaderno y su log empiezan con "ronda 0 ya hecha". Sus predicciones están en `data/cv_resnet50/pred_fold0.csv`.

## Pesos del modelo

PEGA_AQUÍ_TU_ENLACE
