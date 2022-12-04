_Autor: Eduardo Acosta Hernández_

Nvidia NeMo es un framework para hacer uso de herramientas de Automatic Speech Recognition, Natural Language Processing y Text To Speech, por lo tanto para hacer uso de estas herramientas en la nube, se debe de implementar un servidor que haga la transcripción de audio y regrese texto.

En esta página se mostrarán los pasos para instalar Nvidia NeMo, implementar el Servidor, así como la función básica de transcripción usando un modelo STT.

Para este proyecto se realizó una implementación local del servidor en un ambiente virtual, usando la versión más reciente de Nvidia NeMo en WSL Ubuntu versión 1

## Requerimientos para hacer uso de Nvidia NeMo
* Python 3.6 o superior

  Se puede acceder al sitio oficial de Python para [descargar](https://www.python.org/downloads/)
* Pytorch 1.8.1 o superior

  Se puede acceder al sitio oficial de Pytorch para [descargar](https://pytorch.org/get-started/locally/)

* Tarjeta gráfica Nvidia


## Creación del ambiente virtual 

En la terminal navegar hacia el directorio en el que se implementará el servicio

En el directorio crear un ambiente virtual usando el siguiente comando

`python3 -m venv venv`

Activar el ambiente virtual

`. venv/bin/activate`

#### NOTA: Los siguientes pasos deben realizarse en la carpeta con el ambiente virutal activado

## Instalación de Nvidia Nemo

Para este proyecto se realizó una instalación local de la versión más reciente de Nvidia NeMo en WSL Ubuntu versión 1

Desde la terminal introducimos el siguiente código

```
apt-get update && apt-get install -y libsndfile1 ffmpeg
pip install Cython
pip install nemo_toolkit['all']
```

En caso de que se requieran permisos adicionales sustituir por el siguiente código:

```
sudo apt-get update && sudo apt-get install -y libsndfile1 ffmpeg
pip install Cython
pip install nemo_toolkit['all']
```

Para más información se puede acceder al [repositorio oficial de Nvidia NeMo](https://github.com/NVIDIA/NeMo)

## Servidor
En este apartado se mostrarán los pasos para implementar el servidor así como la función de transcripción

## Instalación Flask y wget

Se usará la librería Flask para levantar el servidor y wget para descargar los audios desde un bucket S3

```
pip install Flask
pip install wget

```
## Crear un script de python en cualquier IDE
1. Importamos librerías y paquetes
```python
from flask import Flask, request, jsonify
import nemo.collections.asr as 
import wget
from os import remove
```
2. Creamos el servidor y una ruta con el método post
```python
nemo_server = Flask(__name__)
@nemo_server.route("/Nvidia",methods=["POST"])

```
3. Creamos la función de transcripción en la ruta

```python
def Nvidia():
    #Hacemos el request del json
    contenido = request.json
    #Creamos un url con la información recibida
    url=contenido["data"]["audio_response_link"]
    #Descargamos el audio del url
    filename=wget.download(url)
    #Inicializamos el modelo de speech to text
    quartznet=nemo_asr.models.EncDecCTCModelBPE.from_pretrained(model_name="stt_enes_conformer_ctc_large_codesw")
    #Introducimos el audio en una lista
    files=[filename]
    #Variable raw text para almacenar la transcripción
    raw_text = ''
    print("test")
    #Realizamos la transcipción del audio
    for fname,transcription in zip(files,quartznet.transcribe(paths2audio_files=files)):
        #Almacenamos la transcipción en el string raw_text
        raw_text=transcription
    #Imprimimos para verificar la transcripción
    print(f"Raw text: {raw_text}")
    #Imprimimos para verificar que raw_text se mantuvo como string
    print(f"Type: {type(raw_text)}")
    #Eliminamos el audio para liberar memoria
    remove(filename)
    #Regresamos la transcipción en un json
    return jsonify({"transcripcion":raw_text})
    
```
4. Levantar y activar el servidor

``` python
if __name__ == '__main__':
    nemo_server.run(debug=False,host='0.0.0.0',port='8080')
```
5. En terminal ejecutar el archivo.py y se mostrará lo siguiente en terminal

![image](https://user-images.githubusercontent.com/79871977/205514050-c85a9f09-8e90-4e77-96db-0217bd25de53.png)

Ingresa a este [link](https://github.com/Natural-Language-Processing-ITESM-Team/NvidiaNeMo/blob/main/nvidia_nemo_server.py) para acceder al archivo implementado en este proyecto.