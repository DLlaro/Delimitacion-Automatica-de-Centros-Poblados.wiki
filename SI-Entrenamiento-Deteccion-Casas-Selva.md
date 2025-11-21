# [Notebook de entrenamiento para segmentación por instancias](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Deteccion-de-casas/Deteccion-De-Instancias)

## Descripción General
Notebook usado para el entrenamiento del modelo de Deteccion de Casas en la Selva Peruana

## Requisitos:
- `torch` - PyTorch para deep learning
- `torchvision` - Utilidades de visión computacional para PyTorch
- `torchaudio` - Procesamiento de audio para PyTorch
- `detectron2` - Framework de Facebook Research para detección de objetos y segmentación de instancias
- `cv2` (OpenCV) - Procesamiento de imágenes
- `geopandas` - Análisis de datos geoespaciales vectoriales
- `shapely.geometry` - Manipulación de geometrías (Point, Polygon, etc.)
- `rasterio` - Lectura y escritura de datos raster geoespaciales (GeoTIFF)
- `matplotlib.pyplot` - Visualización de gráficos e imágenes
- `detectron2` - Framework de Facebook Research para detección de objetos y segmentación de instancias

## Archivos Utilizados por el Modelo

### Archivos de Entrada

**Datos de Entrenamiento:**
- `coco_casas_train.json` - Archivo de anotaciones en formato COCO con las etiquetas de casas
- `images/` - Directorio con imágenes GeoTIFF (.tif) para entrenamiento
  - Ejemplo: `iparia_ucayali_10.tif`

**Datos Geoespaciales:**
- `capa_unida.gpkg` - GeoPackage con polígonos de centros poblados (CCPP)
- `poligonos_total.gpkg` - GeoPackage con polígonos totales de CCPP (contiene campos `IDCCPP_17` y `NOMCCPP_17`)

**Datos de Prueba:**
- `images_test/` - Directorio con imágenes GeoTIFF nuevas para evaluación del modelo

### Archivos de Salida

**Modelo Entrenado:**
- `output/model_final.pth` - Pesos del modelo Mask R-CNN entrenado
- `output/` - Directorio completo copiado a `output_maskrcnn/` en Google Drive

**Resultados Geoespaciales:**
- `casas_detectadas.gpkg` - GeoPackage con puntos de casas detectadas, incluyendo CCPP y scores de confianza (capa: `casas_pred`)
- `ccpp_con_casas.gpkg` - GeoPackage con polígonos de CCPP y conteo de casas por centro poblado (capa: `ccpp_casas`)

### Archivos de Configuración Preentrenados
- Modelo base de Detectron2: `COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x.yaml`
- Pesos preentrenados descargados automáticamente desde el model zoo de Detectron2

## Etapas realizadas

### [Configuración Mask R-CNN para Detectron2]()

**Parámetros:**

- `cfg.DATASETS.TRAIN = ("casas_train",)`
- `cfg.DATASETS.TEST = ()`
- `cfg.MODEL.WEIGHTS = model_zoo.get_checkpoint_url("COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x.yaml")`
- `cfg.SOLVER.IMS_PER_BATCH = 2`
- `cfg.SOLVER.BASE_LR = 0.00025`
- `cfg.SOLVER.MAX_ITER = 500`
- `cfg.MODEL.ROI_HEADS.NUM_CLASSES = 1`

**Descripción:**

Configura un modelo Mask R-CNN con backbone ResNet-50 y FPN (Feature Pyramid Network) para entrenamiento en segmentación de instancias personalizada.
El modelo carga pesos preentrenados en COCO y se ajusta para detectar una única clase mediante `NUM_CLASSES = 1` (además de la clase background).
El entrenamiento utiliza el dataset `"casas_train"` sin conjunto de validación explícito. Se procesan 2 imágenes por batch con una tasa de aprendizaje base de 0.00025.
El parámetro `MAX_ITER = 500` establece 500 iteraciones de entrenamiento, lo cual es relativamente bajo y apropiado para fine-tuning rápido o pruebas iniciales.

### [Entrenamiento con DefaultTrainer de Detectron2]()

**Parámetros:**

- `cfg`: Objeto de configuración previamente definido
- `resume=False`: No reanudar desde un checkpoint previo

**Descripción:**

Inicializa y ejecuta el proceso de entrenamiento del modelo Mask R-CNN usando la clase `DefaultTrainer` de Detectron2.

El método `resume_or_load(resume=False)` carga los pesos preentrenados especificados en la configuración sin intentar reanudar un entrenamiento previo.

Finalmente, `trainer.train()` ejecuta el bucle de entrenamiento completo durante las 500 iteraciones definidas en `cfg.SOLVER.MAX_ITER`, optimizando el modelo para la detección de la clase única en el dataset "casas_train".

### [Inferencia y Visualización con Detectron2]()

**Parámetros:**

- `test_img_name = "iparia_ucayali_10.tif"`: Nombre de la imagen de prueba
- `test_img_path`: Ruta completa a la imagen en el directorio `IMG_DIR`
- `scale=1.0`: Escala de visualización
- `instance_mode=ColorMode.IMAGE_BW`: Modo de visualización con imagen en blanco y negro de fondo

**Descripción:**

Realiza inferencia sobre una imagen de prueba y visualiza las detecciones del modelo entrenado.
La imagen se carga en formato BGR con OpenCV y se convierte a RGB para visualización correcta. El `predictor` procesa la imagen y genera predicciones de segmentación de instancias.
Las instancias detectadas se transfieren a CPU y se imprime el número total de casas detectadas.
La clase `Visualizer` dibuja las máscaras de segmentación, cajas delimitadoras y etiquetas sobre la imagen original. El resultado se muestra con Matplotlib en una figura de 10x10 pulgadas sin ejes visibles.

### [Lectura de GeoTIFF y Capa Vectorial CCPP]()

**Parámetros:**

- `test_img_path`: Ruta de la imagen GeoTIFF de prueba
- `CCPP_GPKG`: Ruta al archivo GeoPackage con centros poblados (`"capa_unida.gpkg"`)
- `LAYER_CCPP = None`: Nombre de la capa a leer (None lee la capa por defecto)

**Descripción:**

Extrae la información geoespacial del GeoTIFF y carga la capa vectorial de Centros Poblados (CCPP) para análisis posterior.

Con `rasterio` se abre el archivo GeoTIFF para obtener la transformación afín (`transform`) que relaciona coordenadas de píxel con coordenadas geográficas, y el sistema de referencia de coordenadas (`crs_raster`).

Posteriormente, se lee el GeoPackage con `geopandas` que contiene información vectorial de centros poblados. Si no se especifica una capa particular, se carga la capa por defecto del archivo.

Finalmente, se imprimen las columnas disponibles y las primeras filas del GeoDataFrame para inspeccionar la estructura de los datos vectoriales.

### [Join Espacial entre Casas Detectadas y Centros Poblados]()

**Parámetros:**

- `gdf_pred`: GeoDataFrame con las casas detectadas (puntos)
- `gdf_ccpp`: GeoDataFrame con los centros poblados (polígonos)
- `CAMPO_ID_CCPP = "IDCCPP_17"`: Campo identificador del centro poblado
- `CAMPO_NOM_CCPP = "NOMCCPP_17"`: Campo con el nombre del centro poblado
- `how="left"`: Mantiene todas las casas, incluso si no caen en ningún polígono
- `predicate="within"`: Condición espacial (punto dentro del polígono)

**Descripción:**

Realiza un join espacial para asignar a cada casa detectada el centro poblado (CCPP) correspondiente según su ubicación geográfica.

La función `sjoin` de GeoPandas cruza los puntos de casas detectadas (`gdf_pred`) con los polígonos de centros poblados, seleccionando únicamente los campos de identificación, nombre y geometría del CCPP.

El predicado `"within"` verifica si cada punto cae dentro de un polígono. El tipo `"left"` garantiza que todas las casas se conserven en el resultado, asignando valores nulos a aquellas que no intersectan con ningún centro poblado.

Finalmente, se imprimen las columnas resultantes y las primeras filas para verificar que el join se realizó correctamente.

### [Inferencia y Visualización en Múltiples Imágenes]()

**Parámetros:**

- `IMG_DIR`: Directorio con las imágenes GeoTIFF
- `sample_imgs = random.sample(all_imgs, 4)`: Selección aleatoria de 4 imágenes
- `metadata = MetadataCatalog.get("casas_train")`: Metadatos del dataset de entrenamiento
- `scale=1.0`: Escala de visualización
- `instance_mode=ColorMode.IMAGE_BW`: Imagen de fondo en blanco y negro
- `figsize=(8,8)`: Tamaño de la figura en pulgadas

**Descripción:**

Realiza inferencia automática sobre múltiples imágenes seleccionadas aleatoriamente y visualiza los resultados de detección.

Primero se construye una lista de todas las imágenes `.tif` disponibles en el directorio. Se seleccionan 4 imágenes al azar usando `random.sample()` para evaluar el desempeño del modelo en diferentes escenas.

Para cada imagen seleccionada, se carga y convierte de BGR a RGB, se ejecuta el predictor para obtener las detecciones de casas, y se transfieren las instancias a CPU.

La clase `Visualizer` dibuja las máscaras de segmentación sobre cada imagen y se muestra el resultado con Matplotlib, incluyendo el nombre del archivo como título y el conteo de casas detectadas en consola.

Este proceso permite evaluar visualmente la capacidad de generalización del modelo en diferentes imágenes del dataset.

### [Evaluación en Imágenes de Prueba Nuevas]()

**Parámetros:**

- `TEST_DIR = "/content/drive/MyDrive/PROYECTO_CASAS/images_test"`: Directorio con imágenes de prueba
- `test_imgs`: Lista de archivos `.tif` en el directorio de prueba
- `metadata = MetadataCatalog.get("casas_train")`: Metadatos del dataset de entrenamiento
- `scale=1.0`: Escala de visualización
- `instance_mode=ColorMode.IMAGE_BW`: Imagen de fondo en blanco y negro
- `figsize=(8,8)`: Tamaño de la figura en pulgadas

**Descripción:**

Evalúa el modelo entrenado en un conjunto de imágenes completamente nuevas que no fueron vistas durante el entrenamiento.

Se cargan todas las imágenes `.tif` desde el directorio de prueba `TEST_DIR`, que contiene datos independientes para validar la capacidad de generalización del modelo.

Para cada imagen de prueba, se realiza la conversión de BGR a RGB, se ejecuta el predictor para detectar casas, y se transfieren las instancias a CPU para su procesamiento.

El proceso imprime el nombre de cada archivo junto con el número de casas detectadas, permitiendo una evaluación cuantitativa rápida. La visualización con `Visualizer` muestra las máscaras de segmentación sobre cada imagen, facilitando la evaluación cualitativa de las predicciones.

Este paso es crucial para verificar que el modelo funciona correctamente en datos no vistos y no está sobreajustado al conjunto de entrenamiento.