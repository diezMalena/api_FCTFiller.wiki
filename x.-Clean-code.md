# Clean code
## Justificación y objetivos
FCTFiller es un proyecto colaborativo en el que participamos **seis** desarrolladores junior, desarrollando funcionalidades de forma coordinada pero independiente, en una metodología ágil como lo es Scrum. En este contexto, por mucho que se pongan unas bases de trabajo comunes, es fácil que haya que _limpiar_ el código de cuando en cuando.

Los objetivos que se buscan con esto son dos:
1. Limpiar el código que se ha hecho hasta la fecha.
2. Establecer unas bases para desarrollar el código de forma más organizada y limpia.

¿A qué nos referimos con _limpiar_ el código? Podemos dividirlo en varias tareas:

## Eliminar código sobrante
### Código relacionado con la depuración de errores
Durante el desarrollo, utilizamos funciones nativas de los lenguajes y los framework que nos ayudan a saber qué está haciendo nuestro código cuando nos falla algo o, simplemente, queremos probarlo. Son los `error_log()`, `dd()` o `print_r()` de Laravel; y los `console.log()` en Angular. Las llamadas a estas funciones suelen quedarse en el código, aunque sea comentado, tras terminar el desarrollo de una funcionalidad. En ese momento, rara vez tienen utilidad (y, si la tienen, se pueden recuperar fácilmente). 

**Se deben eliminar todas las del código más o menos estable.**

***

### Comentarios innecesarios
Es común que comentemos y descomentemos trozos de código cuando desarrollamos, por miedo a perder trabajo o ideas que nos podrían ser útiles. También es común que nos olvidemos de eliminar el código comentado que ya no nos sirve, así como las ideas que hemos anotado y que ya no aplican al desarrollo.

**Se deben eliminar todas las llamadas a métodos y los fragmentos de código comentados, así como las ideas comentadas, que no aporten nada al desarrollo futuro.**

**Se deben conservar los comentarios que sirvan como guía para entender el código o que contengan ideas para el desarrollo futuro.**

## Documentación de métodos
En un proyecto colaborativo como éste, todos necesitaremos usar métodos que han desarrollado otros compañeros. Al mismo tiempo, desarrollaremos métodos que otros compañeros necesitarán. Para que sepamos usarlos correctamente y depurar nuestro código en caso de que algo falle, **es importante que documentemos los métodos, incluyendo**:
* Explicación de la funcionalidad del método.
* Parámetros (`@param`): tipo y significado.
* Valor devuelto (`@return`): tipo, significado y posibles valores
* Autor o autores (`@author`): `Nombre <email>`

Además, **es conveniente que añadamos comentarios explicando partes del código que creamos que pueden ser vitales o difíciles de entender**

## Formato general común
// Someter a todo el código al mismo formato: autoformeteador, espacios en blanco, líneas de separación para clarificar el código y otros elementos mínimos comunes

## Agrupación métodos (y código) por funcionalidad: #region y #endregion
// Explicar la agrupación y el uso de #region en js, php y html
