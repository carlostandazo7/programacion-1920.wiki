## Diferencia entre NextLine y Next

next() ← lee hasta que se encuentra un espacio.

nextLine() ← Lee todo incluyendo los espacios.

 **Ejemplo:**

System.out.println("Introduzca una oración")

Asignamos a este String s1 lo que introduce el usuario mediante un next():

String s1 = scanner.next()

Si el usuario introduce "Jugaremos en el estadio" el String s1 introducirá únicamente "Jugaremos" ya que deja de leer a partir del primer espacio.

Por otro lado, si utilizamos lo siguiente:

String s1 = scanner.nextLine()

Se leerá toda la oración (Jugaremos en el estadio) ingresada por el usuario, sin importar que contenga espacios.
