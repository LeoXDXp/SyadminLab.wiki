# Crear carpeta ~/.aws y cargar datos desde AWS Educate
```
mkdir -p ~/.aws
```
Los datos en AWS Educate se encuentran en la página previa a iniciar la consola de AWS. Tienen la forma:
```
[default]
aws_access_key_id=.....
aws_secret_access_key=......
aws_session_token=....
```
y deben copiarse a ~/.aws/credentials

# Descargar imagen de aws en la cuenta de usuario local, montando las credenciales como volumen
```
podman run --rm -it -v ~/.aws:/root/.aws:Z amazon/aws-cli --version
```