# IMPLEMENTACION DE CLASE, OBJETOS Y CONSTRUCTORES EN PYTHON
## Leonardo Chuquimarca y José Guerrero
###  * Clases en Python

### La estructura de clase más simple en Python luciría de la siguiente manera:
### ![image](https://user-images.githubusercontent.com/92876939/171737841-675e6403-1175-4976-9996-bcf521543118.png)
### Como se puede ver, la definición de una clase comienza con la palabra clave class, y className sería el nombre de la clase (identificador). Siempre se debe tener en cuenta que el nombre de la clase sigue las mismas reglas que los nombres de variables en Python, es decir, sólo pueden comenzar con una letra o un subrayado _, y sólo pueden contener letras, números o guiones bajos. Además, según PEP 8 (Guía de estilo para la programación en Python), se recomienda que los nombres de las clases estén capitalizadas.
### Los métodos son cómo funciones en Python, ya que se definen con la palabra clave def y cuentan con el mismo formato que las funciones. En nuestra clase, vamos a definir un método que imprima el nombre (name) y la escuela (school) de una persona (Person). La clase se verá de la siguiente manera:
### ![image](https://user-images.githubusercontent.com/92876939/171737742-d47e9f85-59e4-450b-b32a-20229be87442.png)

### * Objetos en Python

### Las clases por sí mismas, no son más que modelos que nos servirán para crear objetos en concreto. Podemos decir que una clase, es el razonamiento abstracto de un objeto, mientras que el objeto, es su materialización. A la acción de crear objetos, se la denomina instanciar una clase y dicha instancia, consiste en asignar la clase, como valor a una variable:
### ![image](https://user-images.githubusercontent.com/92876939/171741475-402262ec-7fde-4e0f-9e2b-812c36e68c7f.png)

### * Constructores en Python

### La función constructora se utiliza para inicializar todos los atributos de la clase. El nombre de esta función constructora es el mismo que el de la clase. El concepto de función constructora es el mismo en Python pero, el nombre de la función constructora es __init__() para todas las clases.
![image](https://user-images.githubusercontent.com/92876939/171742375-d0fa13b5-b4b1-4070-9df9-e5530cfcecea.png)
### La diferencia entre java y Python, es que en los lenguajes de programación Java, existe un concepto llamado constructores múltiples donde podemos crear tantos constructores para una sola clase como queramos. Desafortunadamente, no podemos definir varios constructores para una sola clase en Python. Un método general para sortear esta limitación es utilizar un constructor de parámetros predeterminado. Un constructor de parámetros predeterminado es el que asigna automáticamente un valor a sus atributos de clase si no se pasa ningún parámetro al crear el objeto de clase. 


### * Bibliografías:
### Programacion.net, Cómo funcionan las clases y objetos en Python (2021). Obtenido de: https://programacion.net/articulo/como_funcionan_las_clases_y_objetos_en_python_1505
### uniwebsidad, Programacion Orientada a Objetos (2013). Obtenido de: 
https://uniwebsidad.com/libros/python/capitulo-5/programacion-orientada-a-objetos
### DelftStack, Constructores múltiples de Python (2020). Obtenido de:
https://www.delftstack.com/es/howto/python/python-multiple-constructors/#:~:text=Constructores%20en%20Python,-En%20lenguajes%20de&text=La%20funci%C3%B3n%20constructora%20se%20utiliza,()%20para%20todas%20las%20clases.