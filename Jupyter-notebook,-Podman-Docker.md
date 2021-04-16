# Jupyter notebooks en podman

## Pasos

1. Acceder a mti.sipat.cl:9090, con el usuario y la contraseña entregadas
2. Una vez autenticado, después de familiarizarse con la herramienta, ir a la sección **Terminal**, en la parte inferior izquierda

3. Ejecutar los siguientes comandos, y comparar
```
docker ps
podman ps
```

* Opcionalmente, puede cambiar al usuario docker-user:
```
su -l docker-user
docker ps
````

4. Cada uno tiene asignado una VM, a la cual puede acceder mediante ssh, con el usuario root
```
ssh <ip> -lroot
```
5. Una vez en su VM, cree su usuario local, el cual puede tener cualquier nombre, siempre que no tenga espacios ni tildes. Ej:
  * Luego, proceda a asignar una contraseña a su usuario
  * Finalmente acceda como el usuario
```
useradd -U calcetin.con.rombosman
passwd calcetin.con.rombosman
su -l calcetin.con.rombosman
``` 
5. Una vez allí, con podman, ejecutar:
```
podman run --rm -ti --name jupy-note -p 8888:8888 jupyter/scipy-notebook
```

* Existen múltiples imagenes de jupter notebooks listas con distintas librerias para diversas tareas
  - [Imagenes disponibles]()
  - [Container Options for Jupy notebooks](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/common.html#notebook-options)

* 
```
podman run --rm -ti --name jupy-note -p 8080:8888 -h <> jupyter/scipy-notebook
```


* 
```
mkdir -p ~/jupy-vol/
podman run --rm -ti --name jupy-note -p 8080:8888 -v $HOME/jupy-vol/:/home/jovyan/work jupyter/scipy-notebook


```