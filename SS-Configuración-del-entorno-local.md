# Configuración para el modelo de delimitación de centros poblados en la selva
Pasos para entrenar y ejecutar el prototipo funcional que integra el modelo de Segmentacion Semántica que delimita los centros poblados rurales de la selva

## Requerimientos de hardware

- **GPU NVIDIA** con soporte para CUDA (mínimo recomendado: 6 GB VRAM). Actualizar los controladores estándar de la gráfica : https://www.nvidia.com/Download/index.aspx
- **Procesador de 4 núcleos o superior.**
- **Memoria RAM: 16 GB o más.**
- **Al menos 10 GB de espacio libre en disco.**
- **Sistema operativo:** Windows 10/11 (64 bits) con soporte para WSL2.

### Consideraciones:

El modelo desarrollado emplea la librería **TensorFlow 2.20 + CUDA**  para optimizar el procesamiento y acelerar significativamente los cálculos.
Se recomienda consultar [la guía oficial de instalación de TensorFlow](https://www.tensorflow.org/install/pip?hl=es-419#windows-wsl2)
, a fin de obtener información actualizada y considerar posibles cambios u obsolescencias que puedan afectar las indicaciones de este documento.

### Programas a instalar:

-   Windows Subsystem for Linux (WSL 2)
-   Python 3.10
-   Tensorflow 2.20 y CUDA con CUDNN
-   Librerías de python:
    - flask
    - rasterio
    - shapely
    - opencv-python

**1. Entrar en Windows Powershell y ejecutar el siguiente comando para instalar WSL con la distribución de Ubuntu**  
1.1. Instalar WSL
```bash
wsl.exe
```
1.2. Instalar Ubuntu
```bash
wsl --install -d Ubuntu
```
**2. Terminada la instalación, ejecutar WSL**
```bash
wsl
```
**3. Crear un usuario y contraseña para Ubuntu**
Guía Oficial: https://learn.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-username-and-password  
**4. Actualizar Ubuntu**
```bash
sudo apt update && sudo apt upgrade -y
```
**5. Verificar que la GPU funciona en WSL**
```bash
nvidia-smi
```
Si aparece la información de la GPU significa que CUDA está funcionando en WSL2.  
**6. Agregar pythons anteriores para poder descargar python 3.10.X**
```bash
    sudo add-apt-repository ppa:deadsnakes/ppa
    sudo apt update
```
**7. Descargar python 3.10**
```bash
sudo apt install -y python3.10 python3.10-venv python3.10-dev
```
y verificamos la versión indique 3.10.X
```bash
python3.10 --version
```
**8. Moverse a ~ (HOME) con:**
```bash
cd ~
```
**Crear el entorno virtual con python 3.10 con el siguiente nombre "tf220"**
```bash
python3.10 -m venv tf220
```
ahora activar el entorno virtual
```bash
source tf220/bin/activate
```
deberia aparecer al inicio de la ruta `(tf220)`usuario:...  
**9. Actualizar pip**
```bash
pip install --upgrade pip
```
**10. Instalar Tensorflow para usar CUDA**
```bash
pip install tensorflow[and-cuda]
```
**11. Verificar la configuración de la GPU**
```bash
python3 -c "import tensorflow as tf; print(tf.config.list_physical_devices('GPU'))"
```
Si se devuelve una lista de dispositivos GPU como la siguiente, entonces se ha instalado TensorFlow correctamente.  
```cmd
[PhysicalDevice(name='/physical_device:GPU:0', device_type='GPU')]
```
**12. Instalar librerías de python necesarias**
```bash
pip install flask rasterio shapely geopandas opencv-python
```
**13. Copiar la carpeta Unet dentro de home en WSL**
- Abre el Explorador de Archivos de windows
- Ingresa la siguiente ruta
     ```bash
     \\wsl.localhost\Ubuntu\home\<tu_usuario>
     ```
dentro de esa ruta pega la carpeta [Unet/Sistema](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp)

**14. Descargar el modelo del link dentro del archivo [modelo_drive](https://github.com/DLlaro/Delimitacion-Automatica-de-Centros-Poblados/tree/main/Selva/Delimitacion%20de%20ccpp/Unet/Sistema/model)**
Una vez descargado el archivo `.keras` pegar dentro del entorno WSL, en el siguiente path:  
```bash
\\wsl.localhost\Ubuntu\home\<tu_usuario>\Unet\Sistema\model\<tu_archivo.keras>
```
