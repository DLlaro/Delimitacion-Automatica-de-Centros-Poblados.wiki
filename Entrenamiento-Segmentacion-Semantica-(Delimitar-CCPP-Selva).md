# [Notebook de entrenamiento para segmentación semántica](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento-de-Unet)

## Descripción General
Script usado para leer los datos de la carpeta [dataset_v0.9sentinel_tif](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento%20de%20Unet/dataset_v0.9sentinel_tif), donde se realizan las siguientes actividades listadas de manera general:

- Carga de los datos
- Split de los datos en train, val, test
- Configuración del modelo:
  - Configuración inicial
  - Compilación
  - Callbacks
- Entrenamiento
- Guardado del modelo
- Evaluación

## Librerías necesarias para entrenar:

pip install: 
- python 3.10.x max
- Tensorflow 2.20
- scikit-klearn
- rasterio
- opencv-python
- segmentation_models
- albumentations

## Funciones Usadas:

### [sm.Unet](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)

- **Construcción de un modelo U-Net** con:
  - Backbone configurable (`resnet34`).
  - Pesos preentrenados con `imagenet` para acelerar la convergencia.
  - Salida de **una sola clase** con activación **sigmoide** para segmentación binaria.

### [model.compile](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)

- **Compilación del modelo** usando:
  - Optimizador **Adam** con `learning_rate=1e-4`.
  - Pérdida combinada **BCE + IoU (bce_jaccard_loss)** para segmentación precisa.
  - Métricas avanzadas:
    - **IOUScore()** para medir superposición entre predicción y ground truth.
    - **FScore()** como equivalente al Dice/F1.

### [EarlyStopping](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)

**Parámetros:**
- `monitor='val_iou_score'`
- `mode='max'`
- `patience=10`
- `restore_best_weights=True`

**Descripción:**
Detiene el entrenamiento automáticamente cuando la métrica `val_iou_score` deja de mejorar.  
El modo `"max"` indica que se considera mejor un valor mayor de esta métrica.  
El parámetro `patience=10` permite tolerar hasta 10 épocas sin mejoras antes de detenerse.  
Al finalizar, `restore_best_weights=True` garantiza que el modelo conserve los mejores pesos obtenidos durante el entrenamiento.

### [ModelCheckpoint](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)

**Parámetros:**
- `filepath="unet_resnet34_v0.9sentinel.keras"`
- `monitor='val_loss'`
- `save_best_only=True`
- `verbose=1`

**Descripción:**
Guarda automáticamente el modelo en el archivo especificado (`.keras`) cada vez que la `val_loss` mejore.  
Con `save_best_only=True`, solo se almacena la versión con el mejor desempeño.  
El modo `verbose=1` muestra mensajes indicando cada guardado.

### **[model.compile()](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)**
**Parámetros:**
- `optimizer=Adam(1e-4)`
- `loss=sm.losses.bce_jaccard_loss`
- `metrics=[sm.metrics.IOUScore(), sm.metrics.FScore()]`

**Descripción:**
Compila el modelo U-Net con el optimizador **Adam** usando un `learning_rate=1e-4`, adecuado para segmentación estable.  
Emplea la pérdida combinada **BCE + Jaccard**, que favorece buena discriminación de bordes y penaliza falsos positivos/negativos.  
Utiliza métricas de segmentación de alto nivel:
- **IOUScore** para medir la superposición entre predicción y máscara.
- **FScore** (o Dice/F1) para evaluar la precisión balanceada del modelo.

### **[model.fit()](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)**
**Parámetros:**
- `train_gen`
- `validation_data=val_gen`
- `epochs=100`
- `verbose=1`
- `callbacks=[early_stop, checkpoint]`

**Descripción:**
Lanza el proceso de entrenamiento con un máximo de 100 épocas, usando los generadores de imágenes y máscaras.  
El parámetro `verbose=1` muestra el progreso detallado en consola.  
Los callbacks garantizan:
- entrenamiento más eficiente,
- prevención del sobreentrenamiento,
- guardado automático del mejor modelo.

El número final de épocas ejecutadas se obtiene con `len(history.history['loss'])`.

### **[model.save()](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)**
**Parámetros:**
- `"unet_resnet34_v0.9sentinel_model.keras"`

**Descripción:**
Guarda el modelo completo en formato `.keras`, incluyendo:
- arquitectura,
- pesos,
- configuración de entrenamiento (optimizer, loss, métricas),
lo cual permite cargarlo posteriormente sin necesidad de recompilarlo.

### **[model.save_weights()](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)**
**Parámetros:**
- `"unet_resnet34_v0.9sentinel_model.weights.h5"`

**Descripción:**
Guarda únicamente los **pesos** entrenados del modelo.  
Este archivo es más liviano y útil cuando se quiere:
- cargar pesos en una arquitectura idéntica,
- o exportarlos a otros formatos.

### **[model.evaluate()](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Entrenamiento%20de%20Unet/entrenar_v0.9sentinel.ipynb)**
**Parámetros por cada evaluación:**
- `train_gen`, `verbose=1`
- `val_gen`, `verbose=1`
- `test_gen`, `verbose=1`

**Descripción:**
Evalúa el modelo en cada uno de los tres conjuntos: entrenamiento, validación y prueba.  
Devuelve un arreglo con tres valores:
1. **Pérdida (loss)**
2. **Índice de Intersección sobre Unión (IoU)**
3. **F1-score (Dice)**

El parámetro `verbose=1` muestra el progreso durante la evaluación.

## Archivos Usados:

### utils.py que contiene -> [split_dataset_por_ccpp](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento-de-Unet/utils.py)

* **Objetivo**:
Divide un conjunto de imágenes y máscaras en train, validation y test, agrupando los tiles por ID de CCPP para evitar que tiles del mismo asentamiento caigan en particiones distintas.

* **Características:**

    - Agrupa tiles por CCPP usando el prefijo "CCPP_" para asegurar consistencia en la división.
    - Genera splits coherentes:
    - Un 10% se destina a test.
    - Un porcentaje del train inicial se asigna luego a validación.
    - Mantiene integridad espacial evitando mezclar tiles del mismo CCPP entre particiones.
    - Permite incluir tiles vacíos (EMPTY) en el conjunto de entrenamiento si se activa el parámetro correspondiente.
    - Construye rutas completas de imágenes y máscaras para facilitar su uso en generadores de datos.
    - Verifica la existencia de cada máscara asociada y reporta errores si faltan archivos.
    - Muestra estadísticas finales detalladas (cantidad de imágenes y máscaras por partición).
    - Devuelve seis listas listas para entrenamiento:
      - train_imgs, train_masks
      - val_imgs, val_masks
      - test_imgs, test_masks

### [TiffDataGeneratorAugmented.py](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento-de-Unet/TiffDataGeneratorAugmented.py)

* **Objetivo**:
Divide un conjunto de imágenes y máscaras en train, validation y test, agrupando los tiles por ID de CCPP para evitar que tiles del mismo asentamiento caigan en particiones distintas.

* **Características:**

  - Carga imágenes TIFF multicanal usando rasterio, preservando la estructura original (C,H,W → H,W,C).
  - Ajusta automáticamente el número de canales:
  - Recorta si la imagen tiene más canales de los necesarios.
  - Replica si tiene menos.
  - Reescala imágenes y máscaras al target_size especificado (por defecto 512×512), usando:
  - Interpolación bilineal para imágenes.
  - Interpolación nearest-neighbor para máscaras (evita distorsión).
  - Normaliza cada tile individualmente a rango [0, 1] mediante min-max.
  - Incluye un pipeline de Data Augmentation basado en Albumentations:
    - Volteos horizontales y verticales.
    - Rotación aleatoria de 90°.
    - Shift-Scale-Rotate con bordes reflejados.
    - Variación de brillo y contraste.
    - Ruido gaussiano.
  - Mantiene sincronía imagen-máscara usando additional_targets={'mask':'mask'}.
  - Convierte máscaras a binario mediante umbral de 0.5.
  - Estructura compatible con Keras heredando de tf.keras.utils.Sequence:
  - Implementa __len__(), __getitem__() y on_epoch_end().
  - Garantiza seguridad multi-thread y shuffling por época.
  - Permite habilitar o desactivar augmentation mediante el parámetro augment.
  - Devuelve tensores listos para entrenamiento en formato (batch, H, W, C) y (batch, H, W, 1).