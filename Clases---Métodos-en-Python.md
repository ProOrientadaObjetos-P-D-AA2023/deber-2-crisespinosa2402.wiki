**Clases en Python**

_Para crear una clase vamos a emplear la palabra reservada class seguido de un nombre escrito en minúscula, a excepción de la primera letra de cada palabra, que se escribe en mayúscula, y sin guiones bajos._

_class Alumno:_

    _pass_

_Aquí introducimos, además, la palabra reservada pass, que sirve para rellenar un espacio que es requerido sintácticamente. En efecto, no tiene ninguna función. Por lo que, por el momento, tenemos una clase de nombre Alumno que está vacía._

_Sabemos que las clases pueden contener funciones, a las que llamamos métodos. Para ello vamos a usar la misma nomenclatura que aprendimos en el apartado anterior, con la diferencia que esta vez todo nuestro código estará indentado cuatro espacios, para indicar que queremos ubicarlo dentro de la clase._

_class Alumno:_

    def saludar(self):
        """Imprime un saludo en pantalla."""
        print("¡Hola, mundo!")

_Todas las funciones definidas dentro de una clase deberán tener, al menos, un argumento, que por convención se lo llama self y es una referencia a la instancia de la clase._

_alumno = Alumno()_

_alumno.saludar()_

**"Al invocar a un método de la clase, no debemos indicar el argumento self, ¡Python hace eso por nosotros!"**

_alumno = Alumno()_

_Alumno.saludar(alumno)_

_**Una clase también puede contener variables, a las que se conoce con el nombre de atributos**_

_Para crear atributos definimos un método especial llamado __init__(), que es invocado por Python automáticamente siempre que se crea una instancia de la clase (conocido también como constructor o inicializador)._

_class Alumno:_

    _def __init__(self):_
        _self.nombre = "Pablo"_

    _def saludar(self):_
        _"""Imprime un saludo en pantalla."""_
        _print(f"¡Hola, {self.nombre}!")_

_Permitir que, al definir una instancia, se pase como argumento el nombre del alumno y éste se almacene en el atributo self.nombre._

_class Alumno:_

    _def __init__(self, nombre):_
        _self.nombre = nombre_

    _def saludar(self):_
        _"""Imprime un saludo en pantalla."""_
        _print(f"¡Hola, {self.nombre}!")_


_alumno = Alumno("Pablo")_

_alumno.saludar()_

**Metodos en Python**

_Un método es una función que constituye un objeto Python, y este, una clase_

_Se pueden crear métodos con def dentro de una clase, pudiendo recibir parámetros como entrada y modificar el estado (como los atributos) de la instancia._

* _Lo métodos de instancia “normales” que ya hemos visto como metodo()_

* _Métodos de clase usando el decorador @classmethod_

* _Y métodos estáticos usando el decorador @staticmethod_

**_Los métodos de instancia:_**

_Reciben como parámetro de entrada self que hace referencia a la instancia que llama al método._

**"El uso de "self" es totalmente arbitrario"**

_Los métodos de instancia:_

* _Pueden acceder y modificar los atributos del objeto._

* _Pueden acceder a otros métodos._

* _Dado que desde el objeto self se puede acceder a la clase con ` self.class`, también pueden modificar el estado de la clase_

_class Clase:_

    _def metodo(self, arg1, arg2):_

        _return 'Método normal', self_

_Y como ya sabemos, una vez creado un objeto pueden ser llamados._

_mi_clase = Clase()_

_mi_clase.metodo("a", "b")_

**Los métodos de clase:**

* _No pueden acceder a los atributos de la instancia._

* _Pero si pueden modificar los atributos de la clase._

_Reciben como argumento cls, que hace referencia a la clase. Por lo tanto, pueden acceder a la clase pero no a la instancia._

_class Clase:_

    _@classmethod_
    _def metododeclase(cls):_
        _return 'Método de clase', cls_

_Se pueden llamar sobre la clase:_

_Clase.metododeclase()_

_# ('Método de clase', __main__.Clase)_

_Pero también se pueden llamar sobre el objeto:_

_mi_clase.metododeclase()_

_# ('Método de clase', __main__.Clase)_

_**Los métodos estáticos:**_

* _Se pueden definir con el decorador @staticmethod_

* _No aceptan como parámetro ni la instancia ni la clase._

* _No pueden modificar el estado ni de la clase ni de la instancia._

* _Pueden aceptar parámetros de entrada._

* _Pueden resultar útil para indicar que un método no modificará el estado de la instancia ni de la clase._

_class Clase:_

    _@staticmethod_
    _def metodoestatico():_
        _return "Método estático"_

_mi_clase = Clase()_

_Clase.metodoestatico()_

_mi_clase.metodoestatico()_

_# 'Método estático'_

_# 'Método estático'_

**Bibliografía:**

* _https://tutorial.recursospython.com/clases/_

* _https://ellibrodepython.com/metodos-estaticos-clase-python_






