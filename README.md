# RitmoRenta
Examen transversal para Desarrollo orientado a objetos, sección 001D, Duoc Uc sede Alameda

Contexto del caso

Caso de negocio: RitmoRenta, arriendo de instrumentos de cuerda

Descripción: Tienda que arrienda guitarras, bajos y violines por días a clientes que no quieren comprar un instrumento. Se registran los instrumentos, sus arriendos y los datos de quienes los arriendan.

Entidades del modelo (jerarquía con herencia): Instrumento (abstracta) con subclases Guitarra, Bajo y Violin. Además, Cliente y Arriendo, que colaboran con los instrumentos.

Interfaz implementada: Arrendable, que define si un instrumento está disponible y cómo cambiar su estado (arrendar y devolver).

Operaciones CRUD: crear, listar, editar y eliminar instrumentos desde la ventana principal. Registrar arriendos desde una ventana secundaria. Devolver un instrumento arrendado, marcándolo nuevamente como disponible.

Regla de negocio propia: un instrumento arrendado no puede volver a arrendarse hasta ser devuelto, y el costo del arriendo depende del tipo de instrumento (recargo para guitarras eléctricas y descuento para violines en arriendos de 7 días o más).

Requisito de interfaz propio: búsqueda dinámica en la tabla de instrumentos, que filtra en tiempo real por código o marca, y validación de formularios con mensajes descriptivos.

Persistencia: base de datos relacional MySQL en tercera forma normal, con DAO/Repository y sentencias parametrizadas.
