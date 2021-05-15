# Construir imagen
Se va a construir una imagen en base a nginx, con un archivo adicional, llamado hello.html, el cual debe personalizar. Luego, debe construir la imagen con el comando:
* Reemplazar en <version> con su nombre o login
```
podman build -t docker.io/leopizarro/mti2020:<version> -f Dockerfile
```

# Subir a dockerhub
Una vez construida la imagen, es necesario autenticarse contra el Registry, que en este caso es dockerhub:

* Con podman:
```
podman login docker.io
```

* Tras autenticarse, se procede a realizar el _push_:
```
podman push docker.io/leopizarro/mti2020:<version>
```

Puede revisar el resultado en [dockerhub](https://hub.docker.com/r/leopizarro/mti2020/tags)