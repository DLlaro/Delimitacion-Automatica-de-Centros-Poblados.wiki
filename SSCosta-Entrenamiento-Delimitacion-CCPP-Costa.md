# [Notebook de entrenamiento para segmentación semántica Costa](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)

## Descripción General
Notebook usado con los datos del archivo [datasetfinal](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/datasetfinal.txt), donde se realizan las siguientes actividades listadas de manera general:

### `[get_image_mask_paths(split)](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/blob/main/Costa/entrenamiento_Costa.ipynb)`

**Parámetros:**
- `split`  
  Cadena que indica el subconjunto del dataset del cual se obtendrán las rutas.  
  Valores típicos: `"train"`, `"val"`, `"test"`.

**Descripción:**
Esta función genera automáticamente las rutas correspondientes a las **imágenes** y **máscaras** de un subconjunto específico del dataset.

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