# Programacion Orientada a Objetos
### Integrantes:
 * Bryan Alao
 * Rafaella Palacios
 * Esther Mendez
 * Freddy Jose Sotomayor

## ¿Que es POO?

La Programación Orientada a Objetos (POO) es un paradigma de programación que organiza el código en clases, objetos, propiedades, métodos y otras estructuras. Se utiliza para desarrollar aplicaciones complejas con un código claro y manejable.

## ¿Cuáles son los pilares fundamentales de la POO?

Los pilares fundamentales de la programación orientada objetos son los siguientes, los cuales ayudan a organizar todo y tener un código más limpio y claro:
1. Objeto
1. Clase
1. Método
1. Herencia
1. Polimorfismo
## ¿Cuáles son las definiciones de cada pilar fundamental de la POO?
* Objeto: Un objeto es una instancia concreta de una clase. Representa una entidad o concepto en el mundo real y contiene tanto datos (llamados atributos o propiedades) como comportamiento (definido por métodos).
* Clase: Una clase es un modelo o plantilla que define la estructura y el comportamiento de los objetos. Contiene la descripción de los atributos y los métodos que los objetos de esa clase pueden tener.
* Método: Un método es una función o procedimiento asociado a una clase. Define las acciones que los objetos de esa clase pueden realizar. Por ejemplo, una clase “Coche” podría tener un método “arrancar”.
* Herencia: La herencia permite crear nuevas clases basadas en una clase existente. La nueva clase hereda los atributos y métodos de la clase base y puede agregar o modificar su comportamiento.
* Polimorfismo: El polimorfismo permite que objetos de diferentes clases respondan de manera similar a un mismo método. Es decir, un método puede tener diferentes implementaciones según la clase del objeto que lo llama.

## ¿Porque los lenguajes orientados a objetos dan soporte a la POO?

Los lenguajes orientados a objetos brindan soporte a la programación orientada a objetos (POO) porque están diseñados específicamente para facilitar la implementación de este paradigma de programación. La programación orientada a objetos es un enfoque que organiza el código en unidades llamadas objetos, que combinan datos y comportamiento relacionado.

Los lenguajes orientados a objetos dan soporte a la Programación Orientada a Objetos (POO) principalmente por las siguientes razones:

*  Abstracción de datos: Permiten representar entidades del mundo real como objetos, con sus propiedades y comportamientos asociados, lo que facilita la modelización de sistemas complejos de manera más natural y comprensible.
* Encapsulamiento: Ofrecen mecanismos para ocultar la implementación interna de los objetos y exponer solo las interfaces públicas, lo que mejora la seguridad y facilita el mantenimiento del código.
* Herencia: Permiten la creación de jerarquías de clases donde las subclases pueden heredar propiedades y comportamientos de las superclases, fomentando la reutilización del código y la organización de clases relacionadas.
* Polimorfismo: Facilitan la implementación de múltiples formas de un mismo método o función, lo que permite que diferentes objetos respondan de manera distinta a una misma llamada, mejorando la flexibilidad y la capacidad de extensión del código.
* Modularidad: Proporcionan herramientas para dividir el código en módulos o paquetes cohesivos, lo que facilita la organización, el mantenimiento y la colaboración en proyectos grandes.

## ¿En qué contexto es apropiado aplicar cada uno de los pilares fundamentales de la POO?

* Encapsulamiento: En situaciones donde se necesita ocultar detalles internos de un objeto y solo exponer el interfaz para interactuar con él. Por ejemplo, en la creación de la clase Personas toda la información sobre éstas (nombre, apellidos, edad... y cualquier otro dato interno que se utilice y que no necesariamente se ve desde el exterior del objeto) está circunscrito al ámbito de dicha persona.
* Abstracción: Cuando se necesita representar conceptos abstractos en tu código. Por ejemplo, en un juego de simulación de una ciudad, puedes tener una clase "Edificio" que es una abstracción general para cualquier tipo de edificio en la ciudad, independientemente de si es una casa, un hospital, una escuela, etc. Esta abstracción te permite manejar características comunes sin ver detalles específicos de cada uno.
* Herencia: Cuando necesitas modelar relaciones jerárquicas entre clases. Por ejemplo, en un sistema de gestión de empleados, puedes tener una clase base "Empleado" y luego heredar de ella para crear clases más específicas como "Gerente", "Desarrollador", "Diseñador", que heredan atributos y comportamientos comunes de la clase base, pero también pueden tener sus propias características únicas.
* Polimorfismo: En situaciones donde necesitas que distintos objetos puedan ser tratados de manera uniforme a través de una interfaz común. Por ejemplo, en un sistema de formas geométricas, puedes tener una clase base "Forma" con un método "calcularÁrea()", y luego diferentes clases derivadas como "Círculo", "Rectángulo", "Triángulo", etc., que implementan este método de acuerdo con su propia lógica. De esta manera, puedes llamar al método "calcularÁrea()" en cualquier instancia de una forma geométrica sin preocuparte por el tipo específico de forma que sea.

