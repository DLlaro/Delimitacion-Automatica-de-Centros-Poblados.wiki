### Descripcion General

El proyecto se dividió en dos entornos de acuedo a la distribución de los centros poblados de la Costa y Selva del Perú.

#### **1. Entorno Controlado (Selva)**  
Los centros poblados rurales de la selva son visibles a simple vista ya que se agrupan en conglomerados rodeados de árboles

En este Entorno:
* Se desarrollo un modelo que identifique dichos centros pobladosy se implementó un prototipo funcional que exporte las delimitaciones inferidas.
  * Para este enfoque se desarrollo un modelo de [segmentacion semántica](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/Selva/Delimitacion-de-ccpp)
* Se entreno un modelo para la identificacion de casas en dichos centros poblados a fin de obtener un recuento del número de casas.
  * Para este enfoque se desarrollo un modelo de [detección de objetos](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/Selva/Deteccion-de-objetos-en-ccpp)

#### **2. Entorno NO Controlado (Costa)**  
Los centros poblados rurales de la costa no son identificados a simple vista, existe dispersión de casas y conglomerados al mismo tiempo.