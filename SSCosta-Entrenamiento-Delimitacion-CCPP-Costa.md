# [Notebook de entrenamiento para segmentación semántica Costa](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

## Descripción General
Notebook usado con los datos del archivo [datasetfinal](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/datasetfinal.txt), donde se realizan las siguientes actividades listadas de manera general:

### [`get_image_mask_paths(split)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**
- `split`  
  Cadena que indica el subconjunto del dataset del cual se obtendrán las rutas.  
  Valores típicos: `"train"`, `"val"`, `"test"`.

**Descripción:**
Esta función genera automáticamente las rutas correspondientes a las **imágenes** y **máscaras** de un subconjunto específico del dataset.

### [`sm.Unet(...)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**
- `backbone_name` — Nombre del encoder preentrenado a usar (p. ej. `resnet34`, `efficientnetb3`, etc.).
- `encoder_weights` — Pesos iniciales del encoder; `'imagenet'` indica que se usarán pesos preentrenados en RGB.
- `classes` — Número total de clases que debe predecir la UNet.
- `activation` — Función de activación de la capa de salida (`softmax` para segmentación multiclase).
- `input_shape` — Tamaño y número de canales de la imagen de entrada `(alto, ancho, canales)`.

**Descripción:**
Construye un modelo UNet utilizando un encoder preentrenado proveniente de la librería `segmentation_models`.  
Permite transfer learning usando pesos de ImageNet y ajusta la arquitectura final para segmentaciones multicategoría mediante una salida `softmax`.  
El parámetro `input_shape` define la resolución de entrada y debe coincidir con la cantidad de canales esperada por el encoder (generalmente RGB).

### [`iou_for_class(class_id)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**
- `class_id` — Identificador numérico de la clase para la cual se calculará el IoU.

**Descripción:**
Genera una métrica personalizada que calcula el **Intersection over Union (IoU)** exclusivamente para una clase específica dentro de una segmentación multiclase.  
Internamente convierte las máscaras one-hot en etiquetas discretas mediante `argmax`, aísla la clase indicada y calcula la intersección y unión para obtener el IoU por clase.  
Devuelve una función métrica compatible con Keras, nombrada dinámicamente como `iou_class_<id>`.


### [`f1_for_class(class_id)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**
- `class_id` — Identificador numérico de la clase para la cual se calculará el F1-score.

**Descripción:**
Construye una métrica personalizada que evalúa el **F1-score (Dice por clase)** para una clase específica en segmentación multiclase.  
Convierte las predicciones y los valores reales en mapas binarios por clase, calcula `precision`, `recall` y finalmente el F1-score para esa clase.  
Devuelve una función compatible con Keras, nombrada como `f1_class_<id>`.


### [`loss = sm.losses.CategoricalFocalLoss() + sm.losses.JaccardLoss()`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**  
(No recibe parámetros directamente; se compone de dos funciones de pérdida)

**Descripción:**
Define la pérdida total como la suma de **Categorical Focal Loss** (para manejar desbalanceo entre clases) y **Jaccard Loss** (para optimizar el solapamiento entre predicción y verdad).  
Esta combinación es útil para segmentación multiclase donde algunas clases son minoritarias.


### [`metrics = [...]`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros utilizados:**
- `sm.metrics.IOUScore(threshold=None, name="iou_score")` — Métrica IoU global.
- `sm.metrics.FScore(threshold=None, name="f1_score")` — F1/Dice global.
- `iou_for_class(0)` — IoU clase fondo.
- `iou_for_class(1)` — IoU clase urbano.
- `iou_for_class(2)` — IoU clase rural.
- `f1_for_class(0)` — F1 clase fondo.
- `f1_for_class(1)` — F1 clase urbano.
- `f1_for_class(2)` — F1 clase rural.

**Descripción:**
Conjunto de métricas usadas durante el entrenamiento del modelo.  
Incluye métricas **globales (IoU y F1)** y métricas **por clase**, generadas dinámicamente mediante las funciones `iou_for_class` y `f1_for_class`.  
Permiten evaluar el rendimiento general y específico en cada categoría del problema de segmentación.

## Clase usada

### [`TIFFDataGenerator`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros del constructor:**
- `image_paths` — Lista de rutas de imágenes TIFF.
- `mask_paths` — Lista de rutas de máscaras TIFF correspondientes.
- `batch_size` — Tamaño del lote utilizado durante el entrenamiento.
- `shuffle` — Indica si se deben mezclar los datos al final de cada época.
- `normalize` — Si es `True`, normaliza cada imagen al rango `[0, 1]`.
- `target_size` — Tamaño final (alto, ancho) al que se redimensionarán imágenes y máscaras.
- `n_channels` — Número de canales que tendrá la imagen de salida (generalmente 3 para RGB).
- `n_classes` — Número total de clases usadas para la segmentación.
- `ignore_index` — Valor en la máscara que será ignorado mediante sample weights.

**Descripción:**
Generador basado en `tf.keras.utils.Sequence` que carga imágenes TIFF y sus respectivas máscaras para tareas de segmentación semántica.  
Lee, adapta y preprocesa cada par imagen–máscara, asegurando que ambas cumplan con el tamaño, número de canales y formato requerido para el modelo.  
Además, aplica normalización opcional, convierte la máscara a formato one-hot y genera sample weights para ignorar píxeles con el valor `ignore_index`.
Permite batching eficiente y mezcla opcional de los datos al final de cada época.