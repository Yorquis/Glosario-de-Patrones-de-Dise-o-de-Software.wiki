**Glosario de Patrones de Diseño de Software!**

**1. Patrón Singleton**

Concepto: El patrón Singleton asegura que una clase tenga solo una instancia y proporciona un punto global de acceso a esa instancia. Es útil cuando se necesita controlar el acceso a recursos compartidos, como bases de datos o archivos de configuración.

Ejemplo: Una clase de configuración que carga los valores al inicio de la aplicación y los mantiene disponibles en toda la ejecución. Al usar Singleton, se garantiza que la configuración se cargue una sola vez y se reutilice.
Uso en casos reales: Se utiliza en la creación de conexiones a bases de datos donde tener múltiples instancias podría causar problemas de consistencia.

![sigleton](https://github.com/user-attachments/assets/5feddff4-fca6-46a7-bb0b-189e8a75969d)



**2. Patrón Observador (Observer)**

Concepto: El patrón Observador define una relación de dependencia uno a muchos entre objetos, de modo que cuando un objeto cambia de estado, todos sus dependientes son notificados y actualizados automáticamente.

Ejemplo: Un sistema de notificaciones donde varios usuarios están suscritos a cambios en una aplicación. Si ocurre una actualización, todos los usuarios suscritos recibirán una notificación.
Uso en casos reales: Se utiliza en sistemas de suscripción, como las notificaciones de cambios en redes sociales.

![observad](https://github.com/user-attachments/assets/cbaf47f8-c6b2-4a99-beba-60aa01b803e6)


**3. Patrón Decorador (Decorator)**

Concepto: Permite añadir funcionalidad adicional a un objeto de forma dinámica sin modificar su estructura. Es útil para extender las capacidades de clases existentes sin alterar su código.

Ejemplo: Una clase básica de "Café" a la que se le pueden añadir decoradores como "Leche", "Azúcar" o "Canela" para personalizar la bebida sin cambiar la clase original.
Uso en casos reales: Se utiliza en la personalización de objetos gráficos en interfaces de usuario.

**4. Patrón Estrategia (Strategy)**

Concepto: Permite definir una familia de algoritmos, encapsular cada uno de ellos y hacerlos intercambiables. Hace que los algoritmos sean independientes de los clientes que los usan.

Ejemplo: Un sistema de cálculo de tarifas de envío donde el método de cálculo puede variar según la ubicación o el peso del paquete.
Uso en casos reales: Se utiliza en motores de recomendación, donde diferentes algoritmos pueden aplicarse según las preferencias del usuario.


![strategy](https://github.com/user-attachments/assets/303777b5-9949-4d7e-9cd2-c70474258acc)



**5. Patrón Fachada (Facade)**

Concepto: Proporciona una interfaz simplificada a un conjunto complejo de interfaces en un sistema. Es útil para hacer más fácil de usar un sistema complejo o enredado.

Ejemplo: Un sistema de reserva de vuelos que tiene varias interfaces para consultar disponibilidad, precios y pagos. La Fachada simplifica todo esto en una sola interfaz para el usuario final.
Uso en casos reales: Se utiliza en sistemas donde es necesario simplificar la interacción con un subsistema complejo.

![fecade](https://github.com/user-attachments/assets/e2fb4037-0a62-4c99-9dbc-1546138d8ac4)



**6. Patrón Modelo Vista Controlador (MVC)**

Concepto: Separa presentación e interacción de los datos del sistema, tiene 3 componentes: el componente Modelo que contiene las funciones y datos básicos. La Vista que presenta los datos al usuario y el componente Controlador que maneja la entrada del usuario (teclas oprimidas, clics del mouse. )y pasa estas interacciones a Vista y Modelo. 

Ejemplo: Se requiere desarrollar un sistema de administración de usuarios básico, es un prototipo inicial y esta propenso a cambios, aun no están definidas las ventanas con las que se van a trabajar y aun requiere mayor información, por lo que mas adelante requiere migrar a otra base de datos.
Uso en casos reales: Se usa cuando existen múltiples formas de interactuar con los datos. Cuando se desconocen requerimientos finales. Ejm: Aplicaciones web, aplicaciones móviles. 

![image](https://github.com/user-attachments/assets/75526fec-4681-4565-aa18-3ccdfb350ddc)
