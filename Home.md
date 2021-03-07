Welcome to the SyadminLab wiki!

# Conocimientos base

* [Markdown Cheat Sheet](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf) 

* Estructura de carpetas en Linux:

![Linux_FS_Structure](https://static.thegeekstuff.com/wp-content/uploads/2010/11/filesystem-structure.png)

Fuente: [Linux FileSystem Structure | https://www.thegeekstuff.com/2010/09/linux-file-system-structure/](https://www.thegeekstuff.com/2010/09/linux-file-system-structure/)

# Algunos parámetros para correr podman/docker run

* -e: Representa una variable de entorno. Debe ir en el formato variable=valor. Si el valor es otra variable de entorno, valor puede ir antecedido por el signo *$*

  * Ejemplo: foo=bar

* -v: Representa el montaje de un volumen. El formato es -v \<ruta absoluta en el host\>:\<ruta en el container\>:Z. El parámetro Z es para SELinux. Una forma simple de visualizar un volumen puede ser como el de una carpeta compartida, ya que en el host se verán los cambios hechos desde el container
  * Ejemplo: /mnt/carpeta_compartida:/opt/:Z

Fuente: [Docker Run Parameters](https://docs.docker.com/engine/reference/commandline/run/)

## Parámetros de docker/podman para exportar la interfaz gráfica/GUI 

`-e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw -e PULSE_SERVER=unix:${XDG_RUNTIME_DIR}/pulse/native -v ${XDG_RUNTIME_DIR}/pulse/native:${XDG_RUNTIME_DIR}/pulse/native:Z`

## Otros

![Dino Snow](https://pbs.twimg.com/media/Ev5dCrUWEAAJhsp?format=jpg&name=small)