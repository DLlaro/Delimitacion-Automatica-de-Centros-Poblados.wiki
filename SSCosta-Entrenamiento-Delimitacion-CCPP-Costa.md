# [Notebook de entrenamiento para segmentación semántica Costa](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

## Descripción General
Notebook usado con los datos del archivo [datasetfinal](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/datasetfinal.txt), donde se realizan las siguientes actividades listadas de manera general:
- Carga de datos
- Creación de generadores
- Construcción del modelo
- Creación de métricas
- Compilación del modelo
- Callbacks
- Entrenamiento
- Testeo

## Librerías a instalar
- numpy
- rasterio
- opencv-python
- tensorflow
- segmentation-models

## Funciones Usadas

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

### [`model.compile(...)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**
- `optimizer` — Optimizador usado en el entrenamiento; en este caso `Adam(1e-4)`, con una tasa de aprendizaje de `0.0001`.
- `loss` — Función de pérdida utilizada; corresponde a la combinación previamente definida de *Categorical Focal Loss* + *Jaccard Loss*.
- `metrics` — Lista de métricas calculadas durante el entrenamiento y validación:
  - `IOUScore` — IoU global sin umbral aplicado.
  - `FScore` — F1/Dice global sin umbral.
  - `iou_for_class(0)` — IoU para la clase *background*.
  - `iou_for_class(1)` — IoU para la clase *urbano*.
  - `iou_for_class(2)` — IoU para la clase *rural*.
  - `f1_for_class(0)` — F1 para la clase *background*.
  - `f1_for_class(1)` — F1 para la clase *urbano*.
  - `f1_for_class(2)` — F1 para la clase *rural*.

**Descripción:**
Compila el modelo UNet configurando el optimizador, la función de pérdida y las métricas que se evaluarán durante el entrenamiento.  
El uso de métricas globales junto con métricas específicas por clase permite monitorear el desempeño general y el comportamiento individual en cada categoría del problema.  
Esta configuración es ideal para segmentación multiclase donde se busca tanto precisión global como análisis por clase.

## Callbacks

### [`EarlyStopping(...)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**
- `monitor` — Métrica a observar para decidir cuándo detener el entrenamiento (`'val_iou_score'`).
- `mode` — Define si la métrica debe maximizarse (`'max'`) o minimizarse.
- `patience` — Número de épocas sin mejora antes de detener el entrenamiento.
- `restore_best_weights` — Si es `True`, restaura los pesos correspondientes al mejor valor monitoreado.
- `verbose` — Nivel de detalle en los mensajes de salida.

**Descripción:**
Detiene el entrenamiento de forma anticipada si la métrica de validación (`val_iou_score`) deja de mejorar después del número definido de épocas.  
Evita sobreajuste y garantiza que se recuperen los mejores pesos registrados durante el entrenamiento.


### [`ModelCheckpoint(...)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb) — mejor modelo

**Parámetros:**
- `filepath` — Ruta donde se guardará el modelo con mejor desempeño.
- `monitor` — Métrica a seguir para seleccionar el mejor modelo (`'val_iou_score'`).
- `mode` — Indica si la métrica debe maximizarse.
- `save_best_only` — Si es `True`, solo guarda cuando hay mejora.
- `save_weights_only` — Si es `False`, guarda el modelo completo (`.keras`).
- `verbose` — Nivel de detalle al guardar.

**Descripción:**
Guarda automáticamente el **mejor modelo** obtenido durante el entrenamiento, de acuerdo a la métrica monitoreada.  
Permite recuperar el modelo más preciso sin requerir volver a entrenar.


### [`ModelCheckpoint(...)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**
- `filepath` — Ruta que incluye el número de época en el nombre del archivo.
- `save_best_only` — Desactivado; se guarda **cada época**.
- `save_weights_only` — Guarda el modelo completo.
- `verbose` — Controla los mensajes de guardado.

**Descripción:**
Genera un respaldo del modelo en **cada época**, independientemente del rendimiento.  
Es útil para análisis posteriores, auditoría del entrenamiento o recuperación por interrupciones.


### [`TensorBoard(...)`](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

**Parámetros:**
- `log_dir` — Carpeta donde se almacenarán los archivos de registro.
- `histogram_freq` — Frecuencia con la que se registran histogramas de activaciones.

**Descripción:**
Activa el monitoreo del entrenamiento a través de TensorBoard, permitiendo visualizar métricas, curvas de aprendizaje, arquitectura del modelo y distribución de activaciones.  
Facilita el seguimiento del entrenamiento de forma gráfica y organizada.

## Predicción y guardado de máscaras (GeoTIFF)

**Parámetros principales del proceso:**
- `test_img_paths` — Lista de rutas de imágenes TIFF utilizadas para generar predicciones.
- `rasterio.open(img_path)` — Abre cada imagen preservando metadatos y estructura geoespacial.
- `meta` — Copia del diccionario de metadatos del archivo original (CRS, transformada, resolución, etc.).
- `img` — Imagen leída desde el TIFF en formato `(H, W, C)` y convertida a `float32`.
- `model.predict(X)` — Modelo UNet multiclase que produce un mapa `softmax` de forma `(H, W, n_classes)`.
- `pred_class` — Mapa final con la clase asignada por pixel (`argmax`), convertido a `uint8`.
- `meta.update({...})` — Actualiza los metadatos para generar un GeoTIFF válido de salida.
- `out_path` — Ruta del archivo TIFF final donde se guardará la predicción.
- `dst.write(pred_class, 1)` — Escribe la máscara predicha en la banda 1 del GeoTIFF.

**Descripción:**
Este bloque procesa cada imagen del conjunto de prueba, realiza la predicción con el modelo entrenado y guarda el resultado como un **GeoTIFF** preservando la información espacial original.  
El procedimiento incluye lectura de la imagen, normalización, expansión a formato batch, predicción multiclase, obtención del mapa de clases mediante `argmax` y escritura del archivo resultante con los metadatos adecuados.  
El resultado es un conjunto de archivos TIFF donde cada pixel contiene su clase predicha, ubicados en la carpeta `/content/predictions`.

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