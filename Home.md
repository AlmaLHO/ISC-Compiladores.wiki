# HOLA, BIENVENIDO

_[Un programa escrito en un lenguaje de programación de alto nivel es llamado programa fuente y no se puede ejecutar directamente en una computadora. Por ello la opción más común es compilar el programa obteniendo un módulo objeto, aunque también, si el lenguaje lo soporta, puede ejecutarse en forma directa pero solo a través de un intérprete.   El código fuente del programa se debe someter a un proceso de traducción para convertirlo a lenguaje máquina o bien a un código intermedio, generando así un módulo denominado "objeto". A este proceso se le llama compilación. Habitualmente la creación de un programa ejecutable conlleva dos pasos: el primer paso se llama compilación y traduce el código fuente, escrito en un lenguaje de programación y almacenado en un archivo de texto, a código en bajo nivel. El segundo paso se llama enlazado en el cual se enlaza el código de bajo nivel generado de todos los ficheros y subprogramas que se han mandado compilar y se añade el código de las funciones necesarias que residen en bibliotecas externas, para que el ejecutable pueda comunicarse directamente con el sistema operativo, traduciendo así finalmente el código objeto a código máquina, y generando un módulo ejecutable.](https://es.wikipedia.org/wiki/Programaci%C3%B3n#Compilaci%C3%B3n)_

El proyecto esta formado por un analizador que muestra la forma en la que funcionan los compiladores al momento de traducir un código. En este proyecto realizamos un análisis semántico donde se obtienen y analizan los tokens del código en una tabla de símbolos donde muestra el significado de cada uno de estos. Debajo de este analizador se encuentra un analizador de sintaxis que verifica que el código haya sido escrito de forma correcta.

### --Interfaz

![](https://i.postimg.cc/vHmYpppp/comp1.png)

### --Ejemplos de ejecuciones

![](https://i.postimg.cc/KvmFtdG1/comp2.png)

![](https://i.postimg.cc/Jzxb1yxp/comp3.png)

![](https://i.postimg.cc/Wb6ZnDBs/comp4.png)