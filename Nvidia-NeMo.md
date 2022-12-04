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

Una vez realizados los pasos anteriores creamos un ambiente virtual (virtual environment)
`python3 -m venv venv`




