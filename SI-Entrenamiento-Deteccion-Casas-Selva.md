# [Notebook de entrenamiento para segmentación por instancias](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Deteccion-de-casas/Deteccion-De-Instancias)

## Descripción General
Notebook usado para leer los datos de la carpeta [dataset_v0.9sentinel_tif](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion-de-ccpp/Entrenamiento%20de%20Unet/dataset_v0.9sentinel_tif), donde se realizan las siguientes actividades listadas de manera general:


## Funciones usadas:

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