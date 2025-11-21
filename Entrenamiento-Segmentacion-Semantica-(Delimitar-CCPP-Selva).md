# [Notebook de entrenamiento para segmentación semántica](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento-de-Unet)

## Descripción General
Script usado para leer los datos de la carpeta [dataset_v0.9sentinel_tif](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento-de-Unet/dataset_v0.9sentinel_tif), donde se realizan las siguientes actividades listadas de manera general:

- Carga de los datos
- Split de los datos en train, val, test
- Configuración del modelo:
  - Configuración inicial
  - Compilación
  - Callbacks
- Entrenamiento
- Guardado del modelo
- Evaluación

## Funciones Usadas:

### [split_dataset_por_ccpp](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento-de-Unet/utils.py)

**  * Objetivo**:
Divide un conjunto de imágenes y máscaras en train, validation y test, agrupando los tiles por ID de CCPP para evitar que tiles del mismo asentamiento caigan en particiones distintas.

**  * Características:**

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

## Funciones Usadas:

### [TiffDataGeneratorAugmented.py](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento-de-Unet/TiffDataGeneratorAugmented.py)

**  * Objetivo**:
Divide un conjunto de imágenes y máscaras en train, validation y test, agrupando los tiles por ID de CCPP para evitar que tiles del mismo asentamiento caigan en particiones distintas.

**  * Características:**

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