Welcome to the Glosario-de-Patrones-de-Dise-o-de-Software wiki!
1. Patrón Singleton
Concepto: El patrón Singleton asegura que una clase tenga solo una instancia y proporciona un punto global de acceso a esa instancia. Es útil cuando se necesita controlar el acceso a recursos compartidos, como bases de datos o archivos de configuración.

Ejemplo: Una clase de configuración que carga los valores al inicio de la aplicación y los mantiene disponibles en toda la ejecución. Al usar Singleton, se garantiza que la configuración se cargue una sola vez y se reutilice.
Uso en casos reales: Se utiliza en la creación de conexiones a bases de datos donde tener múltiples instancias podría causar problemas de consistencia.
2. Patrón Observador (Observer)
Concepto: El patrón Observador define una relación de dependencia uno a muchos entre objetos, de modo que cuando un objeto cambia de estado, todos sus dependientes son notificados y actualizados automáticamente.

Ejemplo: Un sistema de notificaciones donde varios usuarios están suscritos a cambios en una aplicación. Si ocurre una actualización, todos los usuarios suscritos recibirán una notificación.
Uso en casos reales: Se utiliza en sistemas de suscripción, como las notificaciones de cambios en redes sociales.
3. Patrón Decorador (Decorator)
Concepto: Permite añadir funcionalidad adicional a un objeto de forma dinámica sin modificar su estructura. Es útil para extender las capacidades de clases existentes sin alterar su código.

Ejemplo: Una clase básica de "Café" a la que se le pueden añadir decoradores como "Leche", "Azúcar" o "Canela" para personalizar la bebida sin cambiar la clase original.
Uso en casos reales: Se utiliza en la personalización de objetos gráficos en interfaces de usuario.
4. Patrón Estrategia (Strategy)
Concepto: Permite definir una familia de algoritmos, encapsular cada uno de ellos y hacerlos intercambiables. Hace que los algoritmos sean independientes de los clientes que los usan.

Ejemplo: Un sistema de cálculo de tarifas de envío donde el método de cálculo puede variar según la ubicación o el peso del paquete.
Uso en casos reales: Se utiliza en motores de recomendación, donde diferentes algoritmos pueden aplicarse según las preferencias del usuario.
5. Patrón Fachada (Facade)
Concepto: Proporciona una interfaz simplificada a un conjunto complejo de interfaces en un sistema. Es útil para hacer más fácil de usar un sistema complejo o enredado.

Ejemplo: Un sistema de reserva de vuelos que tiene varias interfaces para consultar disponibilidad, precios y pagos. La Fachada simplifica todo esto en una sola interfaz para el usuario final.
Uso en casos reales: Se utiliza en sistemas donde es necesario simplificar la interacción con un subsistema complejo.[Texto del enlace]([Texto del enlace](URL)
)
