Para poder utilizar el Script deberemos subirlo al raíz de nuestro sitio web, de tal manera que podamos acceder a el de la siguiente manera: www.misitioweb.com/undo_hacking.php

Este Script tiene la posibilidad de recibir ciertos parámetros y sus posibles valores que son:
### show (Obligatorio)
1 = muestra por pantalla el resultado en vez de enviar un correo electrónico, no tendrá en cuanta los días a no ser que se pasen por parámetro.

0 = Se enviara el resultado del Script por correo electrónico, no se tendrán en cuenta los días.
### days (Opcional)
Buscara los archivos modificados en los últimos XX días, siendo XX los días. Si se pasa este parámetro se buscaran y compararan las fechas de modificación sin tener en cuenta ficheros y funciones. Si no se pasa este parámetro se revisa el contenido de los ficheros y funciones.

###commons (Opcional)
1 = (Por defecto) Muestra los archivos de la lista que contengan alguna función de las de la lista de funciones.

0 = No muestra los archivos del core 

###manual (Opcional)
1 = (Por defecto) Nos muestra los archivos que no ha podido leer por permisos o porque son de lectura o escritura.

###delete (Opcional y peligroso)
1 = Elimina los archivos, que están en el array de eliminados.

0 = (Por defecto) No realiza ninguna acción.

###delete_htaccess (Opcional y peligroso)
1 = Eliminara todos los archivos .htaccess que encuentre, si tenemos alguno que sepamos que es nuestro 100%, hacemos una copia antes de ejecutar la eliminación.

0 = (Por defecto) No realiza ninguna acción.