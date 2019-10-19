Execution Context

Un execution context es simplemente un entorno en donde el codigo es evaluado y ejecutado el cual es creado por el motor de Javascript. Todo codigo que ecribimos, corre dentro de un execution context o entorno de ejecucion.

## Tipos de Entorno de ejecucion.

### Entorno de Ejecución Global
 1.  Este es el entorno de ejecucion por default o base. El código que **no esta dentro de una función**, esta dentro de este entorno de ejecución.Hace dos cosas **crea el objeto global**, y **establece el valor de this igual a el objeto global.**

### Entorno De Ejecucion De Funciones
2. Cada vez que una función es **llamada o invocada** crea una un entorno de ejecución para esa función.

### Pila de Entornos de Ejecución

La pila de ejecución de entornos es usada para almacenar todas los entornos de ejecución cuando nuestro código corre.
Esta pila sigue la estructura de LIFO(Last in-First Out) es decir, cada vez que se crea un entorno de ejecución este se coloca encima de la pila y cuando se termina de ejecutar esta es sacada de arriba de la pila.

### Como son creados los entornos de ejecucion?

Los entornos de ejecución son creados en dos fases:

1 - **La fase de creación**

2  - **La fase de ejecución**

#### Fase de Creación

Aquí es donde el entorno de ejecucion es creado, y ciertas cosas pasan durante esta creación:

* Se crea el componente **Lexical Environment ( Entorno léxico).**
* Se crea el componente **Variable Environment ( Entorno de variables).**
