#### Loguearse en ECR con las crendenciales indicadas en el paso 7 de la guía AWS ECR Tutorial
* Recuerde reemplazar los valores por los que le correspondan, según lo indicado en el paso 7
* **Reemplazar docker por podman**

```
mkdir -p ~/.aws/
```

```
podman run --rm -it -v ~/.aws:/root/.aws:Z amazon/aws-cli ecr get-login-password --region us-east-1 | *podman* login --username AWS --password-stdin 105016527120.dkr.ecr.us-east-1.amazonaws.com

Ej: podman run --rm -it -v ~/.aws:/root/.aws:Z amazon/aws-cli ecr get-login-password --region us-east-1 | podman login --username AWS --password-stdin 105016527120.dkr.ecr.us-east-1.amazonaws.com
Login Succeeded!
```

* En este punto, la imagen ya se encuentra previamente construida, por lo que es posible saltarse al último paso, mediante
```
podman push mti/nginx:leo 105016527120.dkr.ecr.us-east-1.amazonaws.com/mti2021-nginx:latest
```

* La URI (lo que aparece a la derecha del tag) es lo que es necesario para el paso 4 de la guía AWS ECS Tutorial