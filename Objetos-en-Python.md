**Objetos en Python**

![](https://aprendepython.es/_images/bike-object.jpg)

* _Un objeto es una estructura de datos personalizada que contiene datos y código_

* _Un objeto representa una instancia única de alguna entidad (a través de los valores de sus atributos) e interactúa con otros objetos (o consigo mismo) a través de sus métodos._

*_un objeto es una concreción o instancia de una clase._

**Ejemplo:**

_Un coche tiene la carrocería, el color, las ruedas, el volante, si es diésel o gasolina, el color de la tapicería, si es manual o automático, si acelera o va marcha atrás, etc._

_Todo lo que acabo de describir viene a ser una clase y cada uno de los de coches que has imaginado, serían objetos de dicha clase._

_Para definir una clase en Python se utiliza la palabra reservada class. El siguiente esquema visualiza los elementos principales que componen una clase._

_Todos ellos los iremos viendo con detenimiento en las siguientes secciones:_

![](https://j2logo.com/wp-content/uploads/esquema-de-una-clase-en-Python-1024x474.png)

_Dicha clase establece una serie datos, como ruedas, color, aceleración o velocidad y las operaciones acelera() y frena()._

_Cuando se crea una variable de tipo Coche, realmente se está instanciando un objeto de dicha clase. En el siguiente ejemplo se crean dos objetos de tipo Coche:_

_>>> c1 = Coche('rojo', 20)_

_>>> print(c1.color)_

_rojo_

_>>> print(c1.ruedas)_

_4_

_>>> c2 = Coche('azul', 30)_

_>>> print(c2.color)_

_azul_

_>>> print(c2.ruedas)_

_4_

_c1 y c2 son objetos, objetos cuya clase es Coche. Ambos objetos pueden acelerar y frenar, porque su clase define estas operaciones y tienen un color, porque la clase Coche también define este dato. Lo que ocurre es que c1 es de color rojo, mientras que c2 es de color azul._

Bibliografia: 

_https://aprendepython.es/core/modularity/oop/_

_https://j2logo.com/python/tutorial/programacion-orientada-a-objetos/#poo-clases-objetos_