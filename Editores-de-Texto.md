# Vim

Vim es un editor de texto por consola. Para poder comenzar a escribir se puede presionar la tecla _i_ o la tecla insert. Para acceder a las opciones de guardar, salir u otras similares, el primer paso es salir del modo de edición/escritura presionando _ESC_ (Escape).

Luego, si se presiona la tecla _:_, vim esperará una ultima tecla con la instrucción
(La tecla _+_ representa el paso siguiente y no una tecla a ser presionada)

Algunas de las instrucciones más útiles son:
* Guardar: **w**. Ejemplo: `ESC + : + w`
* Salir: **q**. Ejemplo:  `ESC + : + q`
  * Salir sin aplicar cambios: **q!**. Ejemplo:  `ESC + : + q!`

Combinar guardar y salir:  `ESC + : + wq`

En el caso de **deshacer**, solo basta con `ESC + u`

Una vez que se presiona la tecla ESC, no es necesario volver a repetirla si solo se utilizaran instrucciones como las vistas previamente.