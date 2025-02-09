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


# Parte 3: Documentación de punto de vista de funcional

## Diagrama Componentes&Conector C&C

### Decisiones de diseño y descripción 



# Parte 4: Documentación de punto de vista de información