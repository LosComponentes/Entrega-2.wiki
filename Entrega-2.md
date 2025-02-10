Bienvenidos a la documentación de la entrega 2

# Parte 1: Identificación de requerimientos de calidad

Durante el desarrollo de SaludTech en los Alpes, la calidad del sistema es un elemento crucial debido al carácter médico de la información y la expansión mundial del proyecto. Para asegurar un sistema seguro, eficaz y fiable, se han determinado tres características de calidad esenciales, en concordancia con los propósitos empresariales y las normativas de privacidad.

| Atributo de Calidad | Prioridad | Descripción | Justificación |
| --- | --- | --- | ---|
| Seguridad/Confidencialidad | H | Garantiza la protección de datos médicos sensibles mediante anonimización de imágenes y metadatos y control de accesos | Es fundamental para acatar normativas como la HIPAA y la GDPR, previniendo accesos no permitidos y asegurando la privacidad de los pacientes. La seguridad es esencial para funcionar en mercados con regulaciones rigurosas (por ejemplo, Estados Unidos) |
| Escalabilidad | MH | Permite que el sistema maneje grandes volúmenes de imágenes médicas y metadatos sin degradar su rendimiento ("en promedio un centro de salud puede prover 4TB, donde algunos rozan en las cientos de terabytes") |  Debido a que los centros sanitarios pueden producir terabytes de imágenes médicas, la infraestructura necesita soportar un procesamiento y almacenamiento eficaz, ajustándose a diversos tipos de carga |
| Interoperabilidad | M | Asegura que el sistema pueda integrarse sin problemas con servicios externos, infraestructuras on-premise y APIs de terceros | La plataforma requiere conectarse sin interrupciones con hospitales, laboratorios y servicios de nube (Google Drive, Dropbox, data centers de centros de salud) |

* **Seguridad/Confidencialidad:** La normativa HIPAA exige que los datos médicos no puedan salir de EE.UU., requiriendo control total sobre el almacenamiento y acceso.
* **Escalabilidad:** Un solo hospital genera 4TB de imágenes, por lo que el sistema debe manejar millones de imágenes de múltiples centros sin problemas.
* **Interoperabilidad:** La plataforma debe poder integrarse con infraestructuras locales y servicios en la nube, evitando silos de datos y mejorando la adopción por parte de los hospitales.

### Árbol de utilidad

![Atributos de calidad](https://github.com/user-attachments/assets/74b7e43b-6acb-4ecd-b81d-4349e1b76162)

Template de: https://www.studocu.com/cl/document/duoc-uc/arquitectura-de-software/arbol-de-utilidad/83300105

# Parte 2: Documentación de punto de vista de contexto


[Diagrama Vista Contexto](https://github.com/user-attachments/assets/05401bb6-5cd4-4b6e-8ae2-eb7d16290ee5)

### Decisiones de diseño y descripción 

# Parte 3: Documentación de punto de vista de funcional

## Diagrama Componentes&Conector C&C

[Diagrama Funcional C C (1)](https://github.com/user-attachments/assets/6eebdc6e-6211-4d4e-bdf8-f2d4697ed9d7)

### Decisiones de diseño y descripción 

* En este punto de vista funcional se describe la interacción entre los diferentes servicios del sistema SaludTech de los Alpes (STA). El diagrama muestra cómo los servicios se conectan entre sí, utilizando diferentes patrones de comunicación como Comando, Pub/Sub, Adaptadores (ADP) y Capa de Anticorrupción (ACL) para garantizar que los servicios operen de manera eficiente y segura. A continuación, se describe el modelo y las decisiones de diseño, patrones usados y puntos de sensibilidad.
* Este diagrama de Componente & Conector (C&C) describe los componentes en tiempo de ejecución del sistema, detallando cómo interactúan entre sí los servicios que gestionan el proceso de carga de datos, anonimización, procesamiento de imágenes, entrenamiento de modelos de IA y la administración de cuentas de usuario.
* La nube privada actúa como el centro de almacenamiento y procesamiento de datos. Desde la creación del ambiente en la nube hasta la carga de datos, todos los datos pasan por este centro para ser procesados antes de ser utilizados para el entrenamiento de IA o la disposición de imágenes.
  * Servicios de Procesamiento de Datos: Se incluyen servicios como anonimización de datos, carga de datos a la nube, y mapeo de datos que garantizan que los datos estén preparados para su uso y sean seguros. Que se cuenta como el servicio de Data Partneship. 
  * Servicios de Entrenamiento (Desarrollo) de IA: Estos servicios incluyen la ejecución de pipelines para entrenar modelos de IA utilizando los datos procesados. Estos modelos luego se estructuran para ser utilizados o almacenados en otros servicios.
  * Servicios de Gestión de Suscripciones y Administración de Cuentas: Los servicios que gestionan los permisos de los usuarios, la creación de sus cuentas y las suscripciones a los diferentes planes.
* Como se puede apreciar, la comunicación está totalmente dirigida por los eventos, lo que hace que los servicios estén extremadamente interconectados entre sí. Las interfaces de petición/respuesta se utilizan únicamente para la consulta de datos síncrona, mientras que los tópicos de órdenes y eventos representan el fundamento de nuestra interacción en el sistema. 
* A través de esta arquitectura, contamos con un sistema altamente escalable y también altamente flexible, ya que posibilita que diferentes equipos puedan efectuar modificaciones de manera independiente sin perjudicar otros servicios. También es importante considerar que los distintos servicios disponen de adaptadores y ACLs para prevenir la contaminación en los dominios de cada servicio.

**Patrones Usados y Justificación:**
1. Comando (Request/Reply):
* Uso: Se utiliza para interacciones que requieren una respuesta inmediata y son síncronas. Ejemplos incluyen la creación del ambiente en la nube, la carga de datos a la nube, y la gestión de cuentas de usuario.
* Justificación: Estos servicios necesitan asegurar que la acción solicitada se haya completado antes de proceder con la siguiente operación. El Request/Reply permite garantizar que la respuesta sea recibida antes de continuar con el flujo de trabajo.
2. Pub/Sub (Publicador/Subscriptor):
* Uso: Se utiliza en el procesamiento de imágenes y el entrenamiento de modelos de IA. Los eventos, como "Datos anonimizados" o "Modelo entrenado", se publican y otros servicios que se suscriben a estos eventos realizan acciones en consecuencia.
* Justificación: Este patrón permite una comunicación desacoplada y asíncrona, lo que facilita la escalabilidad y flexibilidad del sistema. Los servicios no necesitan esperar a que el servicio anterior complete su operación, sino que simplemente reaccionan a los eventos que se publican.
3. Adaptador (ADP):
* Uso: El adaptador se utiliza cuando el sistema necesita interactuar con sistemas externos (por ejemplo, sistemas de almacenamiento de datos como Google Drive, Dropbox, u otros sistemas que gestionan imágenes médicas). Los adaptadores transforman los datos en un formato que el sistema STA pueda entender y procesar.
* Justificación: Los adaptadores permiten que el sistema STA integre diversos sistemas externos sin necesidad de modificar la infraestructura interna del sistema, asegurando una comunicación fluida y eficiente con esos sistemas.
4. Capa de Anticorrupción (ACL):
* Uso: Se utiliza para aislar los diferentes contextos de dominio y proteger las interacciones entre sistemas que provienen de diferentes fuentes de datos o servicios.
* Justificación: La ACL garantiza que los datos provenientes de sistemas externos, como las fuentes de datos o servicios de terceros, no interfieran ni contaminen el dominio interno del sistema. Además, asegura que solo los servicios autorizados interactúan con los datos según las reglas de negocio establecidas.

**Puntos de Sensibilidad y Justificación:**
1. Seguridad de los Datos:
* Punto de Sensibilidad: El proceso de carga y procesamiento de datos médicos implica el manejo de información sensible, por lo que se debe garantizar que los datos se gestionen de acuerdo con regulaciones como HIPAA o GDPR.
* Justificación: Los servicios de anonimización de datos y revisión automatizada de datos están diseñados para garantizar que no se expongan datos personales de los pacientes. Además, la ACL y los adaptadores aseguran que las interacciones con los sistemas externos no comprometan la seguridad de los datos internos.
2. Escalabilidad y Flexibilidad:
* Punto de Sensibilidad: El sistema debe manejar grandes volúmenes de imágenes médicas y metadatos provenientes de diversas fuentes, lo que implica una gran carga de trabajo (muchos Terabytes).
* Justificación: La implementación de Pub/Sub permite que los servicios procesen los datos de manera asíncrona, lo que mejora la escalabilidad. Al desacoplar los servicios, el sistema puede crecer sin generar cuellos de botella, y el uso de eventos permite la reacción inmediata ante nuevas solicitudes de procesamiento.

## Vista de módulo

![VistaModulo](https://github.com/user-attachments/assets/4517d67c-f7dc-4a58-a94c-a01d3b7f0b1b)
[Vista de Modulo](https://github.com/user-attachments/assets/4517d67c-f7dc-4a58-a94c-a01d3b7f0b1b)

### **Decisiones de Diseño y Descripción**
En este punto de vista se presentan los distintos módulos de cada uno de los contextos o etapas diseñadas en el sistema. Para modelar esto, se usó el **patrón de modelo de dominio** junto con **Domain-Driven Design (DDD)**, con el objetivo de proporcionar una **arquitectura modular, limpia y mantenible**. La descomposición del sistema en componentes bien definidos facilita la gestión, escalabilidad y modificación a lo largo del tiempo.
El modelo sigue una estructura de **tres capas principales** dentro de cada módulo:
- **Aplicación**: Contiene la lógica de orquestación y las reglas de negocio de alto nivel.
- **Dominio**: Representa la lógica de negocio pura, asegurando que las reglas del sistema sean independientes de la tecnología.
- **Infraestructura**: Contiene los detalles técnicos como conexiones a bases de datos, adaptadores y mecanismos de integración con servicios externos.
Esta estructura garantiza que el **dominio se mantenga independiente de cualquier implementación externa**, facilitando la extensibilidad del sistema y reforzando el **principio de inversión de dependencias**.
#### **Principales Decisiones de Diseño**
1. **Uso de Seedworks para modularidad y reutilización**  
    Se adoptó el uso de **seedworks** en varias funcionalidades, permitiendo la reutilización de código en diferentes módulos, reduciendo la duplicación y asegurando que las reglas de negocio compartidas permanezcan centralizadas.
2. **Segmentación modular del sistema**  
    Se estructuraron los módulos en **distintas áreas funcionales**, cada una diseñada para cumplir una responsabilidad específica dentro del sistema. Estas áreas incluyen:
    - **Manejo de datos y monetización**
    - **Seguridad por país**
    - **Indexación y distribución de datos**
    - **Entrenamiento y extracción de modelos de IA**
    - **Limpieza y canonización de datos**
    - **Atención al cliente y autenticación**
    La segmentación garantiza una **clara separación de responsabilidades**, permitiendo que distintos equipos trabajen en paralelo sin interferencias.
3. **Diseño orientado a eventos**  
    La arquitectura está pensada para facilitar la **comunicación asíncrona entre los módulos**, minimizando dependencias rígidas y mejorando la escalabilidad del sistema.
4. **Protección de los dominios con Capa de Anticorrupción (ACL)**  
    Para evitar la contaminación del dominio con datos no estructurados o provenientes de servicios externos, se implementaron ACLs que transforman y filtran la información antes de que impacte el modelo de dominio.
#### **Puntos de Sensibilidad**
- **Gestión de dependencias e interfaces**  
    La arquitectura basada en modelos de dominio y la inversión de dependencias exige un **uso disciplinado de interfaces** para evitar la contaminación del modelo de dominio.  
    Un mal uso de dependencias podría afectar **la escalabilidad y flexibilidad del sistema**.  
    Es fundamental reforzar buenas prácticas en el uso de **genéricos e interfaces** para asegurar una comunicación clara entre capas y módulos.
- **Uso intensivo de seedworks**  
    Cualquier cambio en una funcionalidad común puede **impactar múltiples módulos simultáneamente**. Por ello, es necesario un proceso de **planificación y pruebas robustas** para evitar efectos adversos en otros módulos.
#### **Puntos de Tradeoff**
- **Complejidad Cognitiva y Mantenibilidad**
       - Aunque DDD mejora la **modificabilidad y la evolución del sistema**, **incrementa la complejidad** para nuevos desarrolladores, quienes deben navegar por diferentes capas y módulos.
    - Se debe contar con una buena documentación y herramientas de visualización para facilitar la comprensión del sistema.
- **Impacto en el Rendimiento**
    - La **segmentación modular y la creación de múltiples capas** pueden afectar ligeramente el rendimiento.
    - Sin embargo, en este caso, se consideró que este impacto era **aceptable** en función de los beneficios obtenidos en términos de claridad y extensibilidad.
Este modelo arquitectónico permite un sistema altamente **modular, flexible y escalable**, donde cada módulo tiene una **alta cohesión y una separación clara de responsabilidades**.
El uso de **DDD, seedworks y diseño orientado a eventos** permite que el sistema evolucione sin afectar otros componentes, asegurando una solución robusta y preparada para el crecimiento futuro.
# Parte 4: Documentación de punto de vista de información