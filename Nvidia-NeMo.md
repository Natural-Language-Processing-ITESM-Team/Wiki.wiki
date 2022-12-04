_Autor: Eduardo Acosta Hernández_
## Requerimientos
* Python 3.6 o superior

  Se puede acceder al sitio oficial de Python para [descargar](https://www.python.org/downloads/)
* Pytorch 1.8.1 o superior

  Se puede acceder al sitio oficial de Pytorch para [descargar](https://pytorch.org/get-started/locally/)

* Tarjeta gráfica Nvidia

## Instalación Nvidia Nemo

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
