# PI: Delimitación automática de centros poblados rurales
## Descripcion General

El proyecto se dividió en dos entornos de acuedo a la distribución de los centros poblados de la Costa y Selva del Perú.

## **1. Entorno Controlado (Selva)**  
Los centros poblados rurales de la selva son visibles a simple vista ya que se agrupan en conglomerados rodeados de árboles

En este Entorno:
* Se desarrollo un modelo que identifique dichos centros pobladosy se implementó un prototipo funcional que exporte las delimitaciones inferidas.
  * Para este enfoque se desarrollo un modelo de [segmentación semántica](SS-Entrenamiento-Delimitacion-CCPP-Selva) **(referido en la documentación como SS)**.
* Se entreno un modelo para la identificacion de casas en dichos centros poblados a fin de obtener un recuento del número de casas.
  * Para este enfoque se desarrollo un modelo de [segmentación por instancias](SI-Entrenamiento-Deteccion-Casas-Selva) **(referido en la documentación como SI)**.

## **2. Entorno NO Controlado (Costa)**  
Los centros poblados rurales de la costa no son identificados a simple vista, existe dispersión de casas y conglomerados al mismo tiempo.
* Se desarrollo un modelo que identifique dichos centros pobladosy se implementó un prototipo funcional que exporte las delimitaciones inferidas.
  * Para este enfoque se desarrollo un modelo de [segmentación semántica](SSCosta-Entrenamiento-Delimitacion-CCPP-Costa) **(referido en la documentación como SSCosta)** con un postprocesamiento a través de regresión logística.