Empezamos con un kahoot 

# Materia
## Compresion 

Existen varios tipos de compression
1. Lossless Compression
  elimina redundaciias statisticas
2. Lossy Compression
  Elimina informacion inecesaria y cosas copiadas
3. Aricmetic Compression

## Lossy Compression
Alguna de la informacion se pierde. no se puede volver a la representacion original de la informacion. Se llegan a aproximaciones inexactas por los metodos. Los que codigos bien hechos hacen que ni se noten (para el usuario) los cambios al original.
Generalmente se usa esto para el stream de videos, e imagenes.

## Lossless Compression
Identifica informacion redundancia por estadistica. No hay perdida de informacion y es perfectamente recosntruible

* Huffman Code
  Construye un arbol binario que nos permite asignar codigos a los simbolos de la representacion original.
  1. Obtener estadisticas de los simbolos que aparecen mas seguido
  2. Se ordenan en una lista en su posibilidad de aparecer en una lista (de menor a mayor)
  3. Se selecciona 2 nodos (L y R) desde la lista de menor probabilidad
  4. 


* LZ77
  1. developed by Abraham (L)emple y Jacob (Z)iv in 19(77)
  2. El principio de este metodo es usar parte de la entrada como diccionario
  3. El encoder mantiene un string intermedio o buffer llamada Window y mueve la data entrada de derecha a izq.
  4. Se aplica en el GZIP
como funciona:
Cada iteracion va a devolver un conjunto (p,n,c) p la cantidad de espacios que debe desplazarse hacia atras para encontrar el longuest match que empieza el diccionario, relativo al cursor. N es el tamaño del match mas largo. C es el siguiente caracter

