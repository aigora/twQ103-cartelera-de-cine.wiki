![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/Logo.jpeg)

Foto 1-Logo

La aplicación es una cartelera de los CINES ETSIDI, con la que podemos reservar nuestros asientos para el mismo día en el que se realice la reserva. Hemos cumplido con todos los objetivos iniciales (ver cartelera con películas, sus horarios con sus salas, ver los asientos disponibles, reservar con todos esos datos y elegir el descuento y el tamaño del menú de palomitas), excepto las críticas a las películas, ya que la reserva se realiza antes de la película, y entonces solo se puede realizar la crítica de la aplicación.
Además, el programa se puede iniciar con el registro de usuarios tanto por parte de clientes, que podrán realizar todas las acciones expuestas, o por parte del administrador, que podrá visualizar las reservas del día y las críticas acerca de la app. 

Estas son las imagenes correspondientes a la entrada como administrador.
Primero nos pregunta el usuario, el cual tenemos que introducir y una vez dado intro nos preguntará por la contraseña.

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/2-Registro%20administrador.png)

Foto 2-Entrada como administrador en la consola

Si los datos son correctos, nos aparecerán las reservas y las críticas:

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/3-%20Registro%20administrador%20codigo.png)

Foto 3-Código entrada como administrador

Ahora vamos a explicar como funciona la parte de los clientes.
En primer lugar introducimos como en el caso del administrador el usuario y la contraseña. Si es correcto y corresponde a un usuario de un cliente, en lugar de aparecer en la consola las reservas y críticas, aparecerá la lista de las películas. Vamos a hacer el ejemplo con el usuario de Patricia:

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/4-Lista%20de%20pel%C3%ADculas.png)

Foto 4-Lista de películas en la consola

Deberemos entonces elegir la película poniendo el número de la película, no el nombre. (Ejemplo: Película 1: BohemianRhapsody, contestamos "Su selección: 1" y pulsamos intro).

A continuación aparecerán los horarios y las salas:

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/5-Lista%20de%20horarios%20y%20salas.png)

Foto 5-Lista de salas y horarios en la consola

Ahora tenemos que seleccionar el número del horario. (Ejemplo: Horario 1: Sala 1 - 11, "Su selección: 1" y pulsamos intro).

Seguidamente, nos aparecen las butacas con sus posiciones (20 o 30 butacas):

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/6-Posici%C3%B3n%20butacas.png)

Foto 6-Posición butacas en la consola

Ahora tendremos que elegir el número de la butaca que queremos para ver la película, siendo las primeras las que están más cerca de la pantalla, y la localización de las filas es idéntico como se muestra a la pantalla, 2 o 3 filas con 10 butacas por fila. (Ejemplo: "Su selección: 30" y pulsamos intro).

Una vez elegido todo lo relativo a la película, nos pregunta el tamaño del menú de palomitas y refresco:

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/7-Lista%20de%20men%C3%BAs.png)

Foto 7-Lista de tamaños de menú en la consola

Elegimos, una vez más por el número de la lista, no por el nombre, y en el caso de que no queramos elegiremos el menú 4. (Ejemplo: Menú 1: Pequeña 6Ç, "Su selección: 1" y pulsamos intro)

Como última selección respecto al tipo de entrada, nos preguntan qué tipo de descuento tenemos. En el caso de que no tengamos ninguno, seleccionamos el descuento 5. Solo podremos elegir un descuento, ya que no son acumulables. En taquilla tendremos que enseñar el documento que verifique que optamos a él.

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/8-Lista%20de%20descuentos.png)

Foto 8-Lista de descuentos en la consola

Elegimos como en todos los casos el número de descuento y en el caso de que no tengamos ninguno, seleccionamos el descuento 5. Solo podremos elegir un descuento, ya que no son acumulables. En taquilla tendremos que enseñar el documento que verifique que optamos a él. (Ejemplo: Descuento 4: FNumerosa - 10 por ciento, "Su selección: 4)

Una vez terminadas todas las preguntas a cerca de las entradas, nos aparece por consola los datos de la reserva, tales como nombre del usuario, nombre de la película y su precio inicial, la hora de la película, la fila y la butaca, tamaño del menú y su precio, la suma del precio de todo, el tipo de descuento y, finalmente, el precio final de la reserva. Esto habrá que enseñarlo en taquilla, donde pagaremos y nos confirmarán el número de sala. Seguido nos pregunta si queremos realizar una crítica acerca de la aplicación:

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/9-Datos%20final%20y%20pregunta%20cr%C3%ADtica.png)

Foto 9-Datos reserva y precio final y pregunta sobre crítica en la consola

Si contestamos "s", como en el ejemplo, nos pedirá que escribamos la crítica y al dar a intro nos despedirá de la app. Salimos de la app pulsando ora vez intro. (Ejemplo: "Su selección: s", pulsamos intro y escribimos "La aplicación funciona bien"). En el caso de contestar "n", nos despide directamente.

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/10-Cr%C3%ADtica%20y%20salida%20de%20la%20app.png)

Foto 10- Crítica y salida de la app

Para terminar con la explicación del funcionamiento de la app, adjuntamos el diagrama de flujo del programa:

![](https://github.com/aigora/twQ103-cartelera-de-cine/blob/master/Images/Diagrama%20de%20flujo%20CINES%20ETSIDI.png)

Foto 11-Diagrama de flujo


Una vez visto cómo funciona la app, vamos a pasar a la explicación del código.
En primer lugar hemos utilizado estructuras para guardar los datos de los usuarios, las películas, los horarios, las butacas,los menús, los descuentos, las críticas y las reservas, ya que en todos se necesita una subdivisión de los datos (como en el caso de usuarios que son el nombre, la contraseña y el numero de usuario que se registra en el programa). Además, en cada caso creamos dos estructuras (p.ejemplo: `struct Usuarios` y `struct Usuarios`) siempre una en singular y otra en plural, ya que las funciones no pueden devolver vectores. La del singular para meter el vector en la estructura, de esta manera la función podrá devolverlo, y la del plural para al ir leyendo el fichero podamos ir incrementando según el número de filas (explicado posteriormente qué hay en cada fila) y conocer así el número total de datos en el fichero.


Por otro lado, las funciones declaradas, que leen los ficheros correspondientes y en algunos casos como el de `criticas.txt`,`reservas.txt`, etc., también las modifican.

La manera de crear los ficheros ha sido, en el caso de usuarios, `películas.txt`, `horarios.txt`, `butacas.txt`, `menus.txt` y `descuentos.txt` ha sido siguiendo esta dinámica.

```Usuarios: id - nombre - contrasena
Peliculas: id - nombre - precio
Horarios: id - idPelicula - sala - hora
Butacas: id - idHorario - fila - butaca - disponible
Menus: id - nombre - precio
Descuentos: id - nombre - porcentaje
```

De esta manera, el fichero al abrir `usuarios.txt` leerá en cada fila todos los datos para un usuario en ese orden (id=1 - nombre=administrador - contrasena=1234) y lo imprimirá en las variables correspondientes de `struct Usuario`. Eso ocurre con todos los ficheros mencionados anteriormente.
