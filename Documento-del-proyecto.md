# Indicadores del proyecto

Miembro del equipo | Commits | LoC | Test | Issues | Incremento
-- | -- | -- | -- | -- | --
Camero Borrego, Tomás | 35 | +800 | 29 | 10 | Entidad participante, componente:tabla de los participantes,  vista de iniciar sesión, despliegue en Docker y despliegue en Vagrant.
González Macho, Ezequiel | 43 | +1500 | 19 | 9 | Funcionalidad iniciar sesión, vista pagina principal, componente: datos usuario y barra de navegación, configuración de Linter y despliegue en pythonAnywhere.
Pérez Ortiz, Ismael | 15 | +800 | 5 | 5 | Vista detalles eventos y su funcionalidad, funcionalidad de los diplomas, funcionalidad de registro en eventos y ayuda en la funcionalidad de los diplomas en Vagrant.
Romero Arjona, Miguel | 35 | +1500 | 10 | 14 | Entidad puntuación, componente: tabla eventos, vista y funcionalidad del perfil de usuario, configuración del Github Actions, fichero .json para datos iniciales y despliegue en Vagrant.
Salado Jurado, Juan | 23 | +800 | 27 | 7 | Entidad evento, funcionalidad de la pagina principal, vista y funcionalidad de la pagina de registro y componente: podio.
TOTAL | 151 | +5400 | 90 | 43 |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

- **Commits**: solo contar los commits hechos por miembros del equipo, no lo commits previos
- **LoC (líneas de código)**: solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
- **Test**: solo contar los test realizados por el equipo nuevos
- **Issues**: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo (Existen algunas issues asignadas a varias personas)
- **Incremento**: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

Las **horas** no se indican debido a que no se han contabilizado durante el desarrollo, pero se estima que cada uno de nosotros ha dedicado alrededor de 60 horas en la realización de las distintas tareas.

***


# Resumen ejecutivo
Nuestro proyecto consiste en la creación de una página web para gestionar los eventos de las jornadas universitarias _Innosoft Days_ y ayudar al comité de Logística. Esta aplicación tiene como objetivo principal gestionar estos eventos, permitiendo el registro de participaciones y la consulta de puntuaciones en dichos eventos, generando un podio en cada uno de ellos para mostrar a los ganadores.

En cuanto a la implementación técnica, la página web se ha desarrollado utilizando herramientas de programación web, como HTML, CSS y algo de JavaScript. Todo esto se ha realizado bajo el framework Django, donde hemos podido aprender más del mismo.
La página web se ha alojado en un PaaS (Platform as a Service), concretamente en PythonAnywhere (enlaces disponibles en el README del repositorio y en la página principal de esta Wiki). Asimismo, se ha desplegado en contenedores Docker, consiguiendo un despliegue continuo para que cada vez que se actualizase la rama _main_ se desplegara en Docker. También se ha conseguido desplegar en Vagrant aunque, eso sí, cambiando la base de datos utilizada (MySQL) por SQLite3.
Sin embargo, aunque se intentó realizar un despliegue automático en PythonAnywhere al igual que lo conseguido con Docker, no nos fue posible, pues la conexión por ssh con este PaaS tenía un coste asociado.
El despliegue en tantas plataformas nos permite despreocuparnos de la infraestructura y la configuración del servidor.

La base de datos utilizada ha sido principalmente para guardar la información sobre los participantes de los eventos, así como las puntuaciones que han obtenido en los distintos eventos, y se han implementado diversas funcionalidades para facilitar la gestión y el control de esta información, como por ejemplo, en la sección del administrador, quien puede modificar todos estos datos.

En cuanto a las pruebas realizadas, se han llevado a cabo diversas pruebas unitarias, de interfaz y de carga para garantizar el correcto funcionamiento y la calidad de la aplicación. Se ha alcanzado una cobertura final de aproximadamente el 91%, lo que demuestra la robustez y confiabilidad de la aplicación.

En resumen, la aplicación desarrollada es una herramienta útil y eficiente para la gestión de eventos de las jornadas Innosoft Days, permitiendo una mejora drástica en la organización de los mismos como se ha ido necesitando desde hacía tiempo. Gracias a esto, los participantes además de registrarse en próximos eventos y consultar puntuaciones de eventos pasados, también podrán obtener un certificado de reconocimiento por haber participado en cada evento, lo que mejora la visibilidad de las jornadas y aumenta la satisfacción general de todos los participantes.


## Descripción del sistema

Para el desarrollo del proyecto hemos utilizado Django, un framework de aplicaciones web basado en Python que proporciona una estructura sólida y un conjunto de herramientas para facilitar la creación de proyectos web complejos. A continuación, vamos a explicar los principales aspectos desde un punto de vista funcional y arquitectónico:

- **Modelos**: Django utiliza un patrón de diseño llamado MVC (Modelo-Vista-Controlador) para separar la lógica de negocio de la interfaz de usuario. Los modelos representan la información de la aplicación, como la estructura de una base de datos. 

- **Vistas**: Las vistas son el componente que controla la lógica de negocio y se encarga de procesar las solicitudes HTTP y devolver las respuestas apropiadas. 

- **Plantillas**: Las plantillas son archivos HTML que se utilizan para mostrar la interfaz de usuario y permiten la inserción de contenido dinámico generado por las vistas. 

- **URLconf**: Los archivos de configuración de URL (URLconf) mapean las URLs de la aplicación a las vistas correspondientes. 

- **Bases de datos**: Django proporciona una capa de abstracción de bases de datos que permite trabajar con diferentes tipos de bases de datos sin tener que preocuparse por las diferencias en la sintaxis. 

- **Formularios**: Los formularios son una forma de recopilar y validar datos de entrada del usuario de manera segura y cómoda. 

- **Administrador**: Django incluye un panel de administración que permite a los administradores gestionar fácilmente la información de la aplicación. 

En términos de arquitectura, un proyecto Django se divide en aplicaciones individuales que se pueden reutilizar en distintos proyectos. Cada aplicación suele tener su propio conjunto de modelos, vistas, plantillas y URLconf. Todas las aplicaciones se integran en un proyecto principal que proporciona la configuración global y las herramientas necesarias para que las aplicaciones funcionen correctamente.


## Visión global del proceso de desarrollo

El proceso seguido en el desarrollo de esta aplicación ha incluido diversas etapas y ha utilizado una serie de herramientas para garantizar la calidad y el correcto funcionamiento del sistema.

En primer lugar, se realizó una lluvia de ideas para saber qué cosas hacían falta a la hora de gestionar los eventos en el comité de Logística, al que todos los miembros del grupo pertenecíamos en las jornadas _Innosoft Days_ del curso 2022/23. Tras esta lluvia de ideas, se analizaron los requisitos para definir las diversas funcionalidades y la estructura de la aplicación, utilizando herramientas como diagramas de flujo y diagramas de clases.

A continuación, se ha procedido a la implementación de la aplicación siguiendo lo descrito en la metodología de gestión de la configuración, disponible en esta misma [wiki](https://github.com/innosoft-innoweb/innosoft-innoweb-1/wiki/Metodolog%C3%ADa-de-Gesti%C3%B3n-de-la-Configuraci%C3%B3n).

A lo largo de la implementación de la aplicación se han ido realizando diversas pruebas, tanto unitarias como de interfaz y de carga, para asegurar el correcto funcionamiento y la calidad del sistema. Estas pruebas se han llevado a cabo utilizando herramientas como UnitTest de Python para las pruebas unitarias y Selenium para las pruebas de interfaz, así como Locust para las pruebas de carga.

Finalmente, se ha desplegado la aplicación en un PaaS (Platform as a Service), concretamente en PythonAnywhere, además de encontrarse disponible también en contenedores Docker y Vagrant, para facilitar su acceso a través de internet y hacerla disponible para los usuarios.


## Entorno de desarrollo

Todos los integrantes del equipo han utilizado el editor Visual Studio Code en los sistemas operativos Windows 10 y Windows 11 indistintamente. Para la instalación y uso del sistema se pueden consultar las instrucciones disponibles en el [README](https://github.com/innosoft-innoweb/innosoft-innoweb-1#readme) del proyecto.


## Ejercicio de propuesta de cambio

Para solicitar un cambio o avisar de una incidencia, está disponible el proceso para la gestión de incidencias en esta misma [wiki](https://github.com/innosoft-innoweb/innosoft-innoweb-1/wiki/Metodolog%C3%ADa-de-Gesti%C3%B3n-de-la-Configuraci%C3%B3n#gesti%C3%B3n-de-incidencias).


## Conclusiones y trabajo futuro

Como conclusión, el equipo ha seguido una buena gestión del proyecto, alcanzando todos los objetivos propuestos inicialmente. Tras una reflexión grupal, las conclusiones que sacamos son las siguientes:

- La aplicación desarrollada es una herramienta útil y eficiente para la gestión de eventos de comité de logística en las jornadas _Innosoft Days_, lo que facilita la organización y el control de estos eventos.

- El uso de PaaS, Docker y Vagrant ha permitido una implementación y despliegue sencillo y cómodo, sin tener que preocuparse por la configuración y la infraestructura del servidor.

- Gracias a la obligación de hacer pruebas nos hemos dado cuenta de la importancia de las mismas, además de ofrecer un sinónimo de robustez y fiabilidad del sistema desarrollado alcanzando una cobertura tan alta.

- La participación activa de todo el equipo de trabajo ha sido clave para el éxito del proyecto, ya que ha permitido una colaboración efectiva y una distribución equilibrada de tareas.

- El uso de mockups al inicio ha sido clave para tener claro el diseño que se pretendía conseguir, reduciendo los tiempos de decisión conforme se iba desarrollando el sistema.

- La realización de pruebas unitarias y de interfaz ha sido esencial para garantizar el correcto funcionamiento y la integración del sistema.

- La documentación del proyecto ha sido importante para el seguimiento y la revisión del mismo, así como para la transmisión de conocimientos al equipo de trabajo.

Para trabajo futuro se pueden plantear distintas alternativas:

- Continuar mejorando y organizando la gestión de eventos en futuras jornadas de la Universidad.

- Aplicar lo aprendido a la organización de eventos de otro tipo.

- Realizar un seguimiento o evaluación del impacto académico tanto del nivel académico como social, pudiendo habilitar una sección de valoraciones para los participantes.

- Compartir los certificados de participación generados a las distintas redes sociales desde la propia aplicación.

- Usar las valoraciones anteriormente propuestas para saber qué preferencias tienen los participantes y en base a esto ofrecer más eventos de ese tipo.

