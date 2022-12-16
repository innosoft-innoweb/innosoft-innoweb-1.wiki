# Metodología de Gestión de la Configuración 

## Estándares de código 

Con la finalidad de mejorar la legibilidad y comprensión a la hora de realizar tareas de desarrollo, se seguirá la guía de estilo de código PEP8 en la medida de lo posible, una de las más populares. 

Además, se definen los siguientes puntos: 

- **Idioma**: se programará en inglés. 

- **Longitud de línea y métodos**: La longitud máxima de líneas será de 88 caracteres. Ningún método debe ser demasiado largo y las estructuras de control pueden ser más largas siempre y cuando la complejidad no sea excesiva. 

- **Documentación**: No se exige la documentación del código mediante comentarios. 

## Políticas de mensajes para commits 

Usaremos una adaptación de la política Conventional Commits. A continuación, describiremos los aspectos más importantes a tener en cuenta. 

La plantilla usada será la siguiente: 

```
<type><scope>: <subject> 
 
[optional body] 
 
[optional footer(s)]
```

Tipos permitidos (**type**): 

- feat (nueva característica) 
- fix (solucionar un bug) 
- docs (cambios en la documentación) 
- style (formateado del código) 
- refactor (refactorización) 
- test (añadir nuevos test o modificar los existentes, no cambia el código de producción) 
- chore (tareas pesadas o repetitivas) 

Además, de deberán seguir las siguientes pautas:  

1. **Alcance (scope)**: en casos normales se indicará la tarea a la que afecta, con el formato: #XXX donde XXX será el número de la tarea en el proyecto en Github. Otros ejemplos de alcance: init, runner, watcher, config, web-server, proxy, etc. 
2. **Asunto (subject)**: empezar la línea en mayúsculas y no terminar con un punto. Límite de unos 50 caracteres. 
3. **Cuerpo Opcional (body)**: las líneas del cuerpo deben estar limitadas a 72 caracteres. Explicar el por qué frente al cómo. 
4. **Pie Opcional (footer)**: contendrá instrucciones de automatización. 
5. Mensajes en inglés y en imperativo. Por ejemplo: “Add new feature” en vez de “Adding” o “Added” 

## Estrategia de ramas 

 

Utilizaremos una adaptación de la estrategia Git Flow. Esta define dos ramas principales, **main** y **develop**. En nuestro caso, al ser un equipo pequeño vamos a prescindir de la rama **develop**. 

La rama **production** es la rama principal, apunta a la última versión en producción. Esta rama será desplegada automáticamente. 

La rama **main** apunta a la última versión de desarrollo. Servirá para producir la próxima release. 

También se crearán ramas de tipo **feature**. Existirá una por cada issue en Github que será implementada en la próxima release, se incluyen aquí todos los tipos de tareas, incrementos funcionales, test, fix etc. Su nombrado debe seguir el siguiente formato: “feature/#XXX-yyyy”, donde XXX indica el número del issue en Github asociado a la tarea con título yyyy. Por ejemplo, para la tarea “Carrito de la compra” asociada al issue #092 en el tablero del proyecto, la rama deberá nombrarse como “feature/#092-carritodelacompra” o simplemente “feature/#092-carrito”, prefiriéndose la versión más simple. 

Así mismo, se crearán ramas de tipo **release**. Se creará una por cada versión mayor de la aplicación, en nuestro caso una a la finalización del proyecto. En esta rama se realizan pequeños cambios, como, por ejemplo, soluciones a errores, cambios de última hora, etc. Su nombrado debe seguir el siguiente formato: “release/X.0.0”, donde X.0.0 indica la versión de la release. Por ejemplo, para la versión 1.0.0, la rama deberá nombrarse “release/1.0.0”. 

En último lugar, también utilizaremos una rama **hotfix**. Esta rama se utilizará para arreglar bugs críticos “en caliente” como su propio nombre indica; en la propia versión de producción. 

## Gestión de incidencias 

Las incidencias se gestionarán a través de la plataforma Github, asociando un proyecto al repositorio, donde asociaremos las diferentes “issues” y “Pull Requests”. El tablero consta de 4 columnas: 

- **Todo**: Incidencias por hacer 
- **In Progress**: Incidencias en progreso 
- **In Review**: Incidencias en revisión 
- **Done**: Incidencias cerradas 

### Creación de incidencias 

Al inicio del proyecto se definen todas las tareas previstas y se añaden como incidencias en el proyecto en Github, asignándoles sus respectivas etiquetas. Durante la vida del proyecto, se podrán añadir nuevas, por ejemplo, para solución de bugs. 

Las etiquetas definidas para el proyecto son las siguientes: 

- Según tipo:	 

  - **[enhancement]** Incrementos funcionales 

  - **[test]** Test de alguna funcionalidad. No modifican código de producción 

  - **[documentation]** Documentos relacionados con el proyecto 

  - **[bug]** Bugs encontrados 

- Según alcance: 

  - **[frontend]** Relacionado con el frontend de la aplicación 

  - **[backend]** Relacionado con el backend de la aplicación 

- Según prioridad:

  - **[necessary]** Debe intentar completarse como máximo en tres días

  - **[urgent]** Debe intentar completarse lo antes posible, no se debe tardar más de un día

  - Por defecto, si una issue no tiene ninguna etiqueta de prioridad se entenderá que no corre prisa completarla

- Otros: 

  - **[help wanted]** Se necesita ayuda de otra persona del equipo 

#### Plantilla para incidendias

Cuando se encuentre un error en la aplicación que deba ser solucionado deberá crearse una issue con la siguiente estructura:

1. Describir el error de forma clara y concisa
 
2. Pasos para replicar el error

3. Imagen del error (Opcional)
 
4. Describir el comportamiento esperado

5. Especificaciones de equipo, navegador, ... donde se ha producido el error

6. Causa del error (Opcional)

En la issue se asignará a la persona que deberá corregir el problema, se añadirán las labels que correspondan y se designará el tablero de trabajo en el apartado *Projects*.

### Revisión de incidencias 
 
Tras la realización de una tarea, se moverá la issue en el proyecto de Github a la columna **In Review**, se abrirá su respectiva Pull Request solucionando los conflictos si los hubiese, y se asignarán dos revisores que deberán analizar el código y probar la funcionalidad añadida en sus máquinas personales. 

Los resultados se deberán plasmar en comentarios en la misma Pull Request, ya sean simples comentarios, mejoras, indicaciones de errores o posibles soluciones a estos. A continuación, el autor de dicha tarea deberá solucionar dichos fallos. Tras la corrección de estos, en caso de que hubiese, se repetirá este proceso hasta la aceptación de la Pull Request. 

### Cierre de incidencias 

Finalmente, el creador de la Pull Request deberá hacer “merge” de dicha rama y cerrar el issue en el tablero, moviéndolo a la columna **Done**. 

## Política de versionado 

Nuestro grupo va a utilizar el denomina Versionado Semántico:  

- **Versión mayor**: solo para cambios mayores. La clave para añadir una nueva versión mayor es ver cuando se rompe la compatibilidad con las versiones anteriores de la API (funciones que ya no se encuentran disponibles, etc). Al inicio del desarrollo, la versión es 0.y.z. Cuando se aumenta el número de versión mayor, se reinician el resto de los números. Será del tipo: ‘1.0.0’  

- **Versión menor**: para cambios menores, no rompe la compatibilidad con la API. Incluye algo de nueva funcionalidad o mejoras. Puede incluir corrección de errores. Cuando se aumenta el número de versión menor, se reinicia el número de versión de patch. Sera del tipo: ‘1.1.0’  

- **Versión de patch**: Se solucionan bugs, no rompe la compatibilidad con la Api y solo se realizan cambios internos para corregir comportamientos incorrectos. No se añade nueva funcionalidad. La semántica será del tipo: ‘1.1.1’, donde “1” es la nueva versión patch.