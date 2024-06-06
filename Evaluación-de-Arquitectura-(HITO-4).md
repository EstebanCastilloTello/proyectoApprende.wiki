# Evaluación de Arquitectura

Para realizar la evaluación de la arquitectura de nuestra solución utilizando el Método de Análisis de Trade-offs de Arquitectura (ATAM), primero identificamos tres concerns importantes del cliente que impactan atributos de calidad y decisiones de arquitectura de la solución. Luego, explicaremos cómo estos concerns impactan dichas decisiones.

## Concerns Importantes y su Impacto

### 1. Modificabilidad
**Concern:**
La capacidad de modificar el sistema fácilmente para añadir nuevas funcionalidades o ajustar las existentes es crucial. Este concern se deriva de la necesidad de adaptarse a los cambios en los requisitos del cliente y la evolución del sistema a lo largo del tiempo.

**Impacto en las decisiones de arquitectura:**
- **Diseño de módulos desacoplados:** Utilizar una arquitectura modular que permita la modificación de componentes individuales sin afectar el resto del sistema.
- **Uso de patrones de diseño:** Implementar patrones como el patrón de diseño de fábrica o el patrón observador para facilitar cambios y extensiones.
- **Documentación clara y mantenible:** Asegurarse de que el código esté bien documentado para que los desarrolladores puedan entender y modificar el sistema fácilmente.

### 2. Rendimiento
**Concern:**
El sistema debe responder de manera eficiente bajo diversas condiciones de carga, garantizando que las consultas y transacciones se realicen en un tiempo razonable.

**Impacto en las decisiones de arquitectura:**
- **Optimización de consultas y acceso a datos:** Diseñar bases de datos y consultas eficientes para minimizar los tiempos de respuesta.
- **Escalabilidad horizontal:** Implementar estrategias que permitan escalar el sistema horizontalmente, como el balanceo de carga y la replicación de bases de datos.
- **Monitoreo y tuning continuo:** Establecer mecanismos de monitoreo del rendimiento y realizar ajustes continuos para mantener un desempeño óptimo.

### 3. Seguridad
**Concern:**
Proteger los datos sensibles y garantizar que solo los usuarios autorizados puedan acceder a la información del sistema es fundamental para mantener la confianza de los usuarios.

**Impacto en las decisiones de arquitectura:**
- **Autenticación y autorización robustas:** Implementar mecanismos de autenticación y autorización fuertes para controlar el acceso al sistema.
- **Cifrado de datos:** Utilizar cifrado para proteger los datos tanto en tránsito como en reposo.
- **Auditoría y registro:** Implementar un sistema de auditoría y registro para monitorear el acceso y las acciones realizadas en el sistema, permitiendo la detección y respuesta ante posibles amenazas.

## Explicación Detallada

### Modificabilidad
Este concern es crítico para mantener la agilidad del equipo de desarrollo, permitiendo responder rápidamente a nuevas necesidades o cambios en los requisitos del cliente. Una arquitectura modular y bien documentada facilita la incorporación de nuevos desarrolladores y la implementación de cambios sin riesgo de introducir errores en otras partes del sistema.

### Rendimiento
El rendimiento es esencial para garantizar una buena experiencia de usuario. Las decisiones arquitectónicas deben enfocarse en optimizar el acceso a datos y permitir el escalado del sistema para manejar cargas mayores sin degradar la experiencia del usuario. El monitoreo continuo ayuda a identificar y solucionar cuellos de botella antes de que afecten al usuario final.

### Seguridad
La seguridad es una preocupación primordial, especialmente en aplicaciones que manejan datos sensibles. Implementar autenticación y autorización robustas, junto con cifrado de datos y auditoría, protege contra accesos no autorizados y asegura la integridad y confidencialidad de los datos del cliente.

## HU Relevantes

1. **Historia:** Como miembro de Apprende quiero un formulario en el cual pueda solicitar información a un posible tallerista, para saber su contacto y su propuesta de taller.
   - **Criterios de aceptación:** Miembro de Apprende puede solicitar información a un tallerista por medio de un formulario. Miembro de Apprende puede revisar la información que le envió el tallerista.

2. **Historia:** Como miembro de Apprende quiero una sección en la cual pueda revisar la información de los talleristas que han enviado sus formularios.
   - **Criterios de aceptación:** Miembro de Apprende puede leer la información de los formularios enviados por talleristas. Miembro de Apprende puede modificar la información de los formularios y este cambio se realizará en la base de datos.

Estos user stories resaltan la necesidad de una arquitectura que facilite la modificabilidad, permita un rendimiento óptimo al manejar múltiples formularios y garantice la seguridad de la información del usuario.

## Nuestro diseño vs los corcerns:

**Modificabilidad**:
    Nuestro proyecto está estructurado de forma modular, teniendo que instanciar distintos códigos para cada parte del proyecto: El buscador, la interfaz con el usuario, creación de formularios. Lo cual nos permite poder hacer iteraciones en ellos si se llega a necesitar algún nuevo aspecto o llegar a modificar alguno, así que este apartado nuestra arquitectura lo cumple.

**Rendimiento**:
    No hemos realizado los distintos módulos tomando en cuenta cuál sería la mejor herramienta para poder realizar lo que se pide en el caso, tanto porque no se ha requerido como por que en este caso no tenemos una forma de poder testear el rendimiento de forma que se enfrente a un caso real. Sin embargo, es posible realizar una refactorización del proyecto y cambio de tecnologías que se sepa de antemano que son las más adecuadas para la realización del producto que estamos realizando. Además de una reestructuración para poder manejar una mejor posible escalabilidad.

**Seguridad**:
    No hemos implementado ningún tipo de seguridad, en teoría cualquier usuario o consumidor de la api relacionada a los formularios puede ver, editar y crear formularios. Se tendría que realizar una verificación, mediante un login tanto para el uso final (mediante una interfaz) como para un uso que consistas en consumir la api, para así poder delimitar las capacidades que poseen los distintos usuarios que se requieran. Además de generar más capas de seguridad en la base de datos encriptando la información delicada de los usuarios para protegerla de forma adecuada.

## Trade-offs:
Realizar estas implementaciones nos requerirá más tiempo para la realización de las mismas debido a que se complejizaría el proyecto, en especial por el apartado de rendimiento donde se requiere una reestructuración total del proyecto haciendo uso de distintos lenguajes de los que usamos (Javascript y Python) y el análisis y diseño de la arquitectura que se pueda adecuar a las necesidades de los stakeholders. Respecto al apartado de seguridad, su implementación nos generaría un impacto, aunque no tan notable, en el rendimiento si llevamos a cabo solo lo que sugerimos en el punto anterior, pero si el concern de seguridad se vuelve una prioridad para los stakeholders, el impacto sí sería más notable al tener que realizar protecciones en muchos más campos que solo el login y base de datos.

# Evaluación de la Arquitectura

La evaluación de la arquitectura reveló que la plataforma actualmente se basa en una arquitectura basada en contenedores utilizando Docker para levantar las APIs. Además, el front-end se compone de código HTML, con CSS y Tailwind CSS para el diseño y estilo. Para la lógica del lado del cliente, se emplea JavaScript, mientras que MySQL se utiliza como sistema de gestor de bases de datos para almacenar y manejar las consultas.

Aunque la plataforma cumple con un rendimiento correcto y aceptable en términos de funcionalidades y tiempos de respuesta, en términos de seguridad no estamos del todo seguros respecto a su validez. Hicimos todas las correcciones necesarias después de las pruebas. Para arreglar las fallas, nos metimos directamente en el código y, en su mayoría, bastó con cambiar una línea para resolver los problemas. Pero con el ID 2, tuvimos que hacer cambios más profundos. Donde tuvimos que agregar condiciones que debían ser checkeadas (rango de precio, tiempo máximo) antes de ingresar un nuevo formulario.


# Iteración de HUs
Tuvimos que ajustar tanto el diseño como el funcionamiento para hacer algunos campos obligatorios y asegurarnos de que se notara. También pusimos límites en algunos valores para evitar errores. Con estas mejoras, buscamos que la plataforma sea más fácil de usar y que los datos estén más protegidos. La mayoría de errores fueron malos códigos de error a la hora de crearlos por primera vez. Gracias al testing, pudimos saber cuáles eran los errores correctos que debiesen haber ido en un principio.


