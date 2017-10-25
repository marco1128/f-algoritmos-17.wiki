# Constructor en Java
### Un constructor es un método especial de una clase que se llama automáticamente siempre que se declara un objeto de esa clase.
### Su función es inicializar el objeto y sirve para asegurarnos que los objetos siempre contengan valores válidos.
### Cuando se crea un objeto en Java se realizan las siguientes operaciones de forma automática:
*  Se asigna memoria para el objeto.
* Se inicializan los atributos de ese objeto con los valores predeterminados por el sistema.
* Se llama al constructor de la clase que puede ser uno entre varios.
### El constructor de una clase tiene las siguientes características:

#### -Tiene el mismo nombre que la clase a la que pertenece.

#### -En una clase puede haber varios constructores con el mismo nombre y distinto número de argumentos (se puede sobrecargar)

#### -No se hereda.

#### -No puede devolver ningún valor (incluyendo void).

#### -Debe declararse público (salvo casos excepcionales) para que pueda ser invocado desde cualquier parte donde se desee crear un objeto de su clase.
## MÉTODO CONSTRUCTOR POR DEFECTO
### Si para una clase no se define ningún método constructor se crea uno automáticamente por defecto.
### El constructor por defecto es un constructor sin parámetros que no hace nada. Los atributos del objeto son iniciados con los valores predeterminados por el sistema.
## INVOCAR A UN MÉTODO CONSTRUCTOR
### Un constructor se invoca cuando se crea un objeto de la clase mediante el operador new.
### Si es necesario invocarlo en otras situaciones, la llamada a un constructor solo puede realizarse desde dentro de otro constructor de su misma clase y debe ser siempre la primera instrucción.
### Si tenemos varios métodos constructores en la clase, podemos llamar a un constructor desde otro utilizando this.
## CONSTRUCTOR COPIA
### Se puede crear un objeto a partir de otro de su misma clase escribiendo un constructor llamado constructor copia.
### Este constructor copia los atributos de un objeto existente al objeto que se está creando.
### Los constructores copia tiene un solo argumento, el cual es una referencia a un objeto de la misma clase que será desde el que queremos copiar.