## Garbage Collector   
Elimina del vector usado para guardar las instrucciones, todos los elementos que tengan un scope mayor al de la última variable por ingresar, una vez recreado el vector sin los valores del Scope pasado, se acomoda el Index del buffer de memoria para que la nueva variable ocupe el espacio de la primera eliminada del vector.   

## Memory Allocator.   
Genera un Buffer con un malloc de 10mb, una vez creado, se hace inicio a cada posición en 0 para limpiar la memoria y asegurar la correcta asignación del spacio.

## Regex como Lexer.  
Se usó la clase Regex para leer la gramática de los archivos de texto leídos. Añadiendo palabras clave y vocabulario.