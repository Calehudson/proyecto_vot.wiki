# Proyecto de Votación para Operación Triunfo 

## Organización del Equipo de Desarrollo, Mantenimiento y Operaciones 

Dado que el equipo está compuesto por 4 integrantes, es importante distribuir los roles de manera que se cubran todas las áreas críticas del proyecto: desarrollo, mantenimiento, infraestructura y soporte. 
Para garantizar un flujo de trabajo eficiente, el equipo se organiza en tres áreas clave: 

1. Organización y planificación: A cargo de la planeación de las tareas de los miembros del equipo, así como de reuniones y fechas de entrega del producto. 
2. Desarrollo de Software: Implementación de la lógica de negocio y la funcionalidad del sistema. 
3. Infraestructura y Despliegue: Gestión de la configuración, servidores y contenedores Docker. 
4. Mantenimiento y Soporte: Ejecución de pruebas, solución de errores, mejoras continuas y atención a incidencias en producción. 

El equipo trabajará en ciclos de desarrollo e iteraciones, con revisiones constantes del código y pruebas antes de liberar nuevas versiones. 

### Flujo de Trabajo del Equipo 

1. Planificación: Se identifican las tareas a realizar y se asignan a los miembros del equipo a través de Microsoft Planner en integración con Microsoft Teams. 
2. Desarrollo: El o los programadores trabajan en sus respectivas áreas (backend, frontend, infraestructura). 
3. Revisión y Pruebas: Se revisa el código, se realizan pruebas unitarias e integrales. 
4. Despliegue: Se libera una nueva versión del sistema usando Docker + GitHub Actions. 
5. Monitoreo y Soporte: Se analizan logs, se monitorean métricas de uso y se resuelven incidencias. 

La decisión de elegir estas áreas y flujos de trabajo se realizó en reunión grupal vía Microsoft Teams y cuya evidencia se muestra en el Anexo B) / Imagen 5 . 
Para mayor constancia se encuentran grabadas, en la plataforma Teams, las reuniones realizadas el 09 y 17 de febrero del 2025. 

## Miembros del Equipo y Roles 

Se definen los roles necesarios para el cumplimiento de los objetivos del presente proyecto, los mismos se detallan en la siguiente tabla. 

Rol | Responsabilidades | Persona a cargo
--- | --- | ---
Líder Técnico | Define la arquitectura del sistema, coordina el desarrollo y revisión de la aplicación. También apoya en la toma de decisiones técnicas. | Melany Herrera
Desarrollador | Implementa el desarrollo de la web, así como las tareas de despliegue en los entornos de trabajo. | Carlos León
Administrador de Infraestructura | Gestiona servidores. Administra la base de datos y realiza copias de seguridad. | Nawel Terha
Líder de gestión del equipo | Organiza las tareas de los miembros del equipo, encargado de la planificación de reuniones y revisión de avances del proyecto. Adicional es quien se comunica con el cliente. | Jesús Cedeño

## Herramientas de Gestión del proyecto 

Se requiere utilizar un modelo de gestión que agilice la realización de las tareas para cada miembro del equipo, priorizando la revisión y entrega de estas de manera continua. Por tal motivo se toma la decisión de utilizar Scrum, dado que permite iteraciones o sprints con tiempos de entrega definidos y permite una rápida adaptación a los cambios en requisitos o tecnología. 

Se adopta dicha metodología por las siguientes razones: 

* El sistema de votación puede necesitar cambios constantes (nuevas reglas, seguridad, cambios en API) y los sprints con duración de tiempo definidos permite realizar mejoras continuas en la aplicación. 
* Scrum establece roles y tareas bien definidas dentro del equipo de trabajo. 
* La gestión de equipo pequeño (4 integrantes) encaja perfectamente en Scrum ya que permite la colaboración y comunicación constante entre los miembros del equipo. 

El equipo se organizará de la siguiente manera: 

Rol | Responsabilidades | Persona a cargo
-- | -- | --
Product Owner | Se asegura de que el equipo trabaje en las tareas más importantes, priorizando la consecución de la lista de tareas pendientes (backlog). Adicional es quien se comunica con el cliente. | Jesús Cedeño
Scrum Master | Guía al equipo a seguir las prácticas ágiles y fomenta la comunicación y mejora continua. Encargado de planificar las tareas y reuniones del equipo. | Melany Herrera
Desarrolladores | Encargado de construir el producto a través de la implementación de nuevas funcionalidades en CodeIgniter. | Carlos León
DevOps | Gestiona la infraestructura, automatización y despliegue, permitiendo la integración y entrega continua (CI/CD). | Nawel Terha

## Herramientas de Gestión de la configuración 

La importancia de las herramientas de gestión de la configuración para el sistema de votación de Operación Triunfo radica en la necesidad de que el desarrollo tenga control de versiones y colaboración de cada miembro del equipo. La elección de GitHub como plataforma principal se basa en la facilidad de uso, soporte para trabajo colaborativo y compatibilidad con herramientas externas como Microsoft. 

Se elige dicha herramienta por las siguientes razones: (Anexo A)) 

* Es la plataforma más utilizada y tiene la mejor compatibilidad con herramientas externas. 
* Soporta GitHub Actions, lo que permite automatizar despliegues en Docker/Kubernetes sin herramientas adicionales. 
* Facilita el trabajo colaborativo con Pull Requests y revisión de código. 
* Es fácil de usar y accesible, incluso para desarrolladores sin experiencia previa en gestión de código.  

Además, GitHub se complementa con herramientas de Microsoft debido a: 

* Facilidad de comunicación por medio de chats individuales, grupales y reuniones virtuales. 
* Permite realizar una organización eficiente por proyectos. 
* Colaboración en documentos en tiempo real. 
* Organización de tareas, permitiendo asignar, priorizar y hacer seguimiento de estas. 

Es importante mencionar que todas las decisiones fueron tomadas en conjunto a través de reuniones presenciales durante clase y vía reuniones en Microsoft Teams como lo muestra en Anexo B) / Imagen 5, en dichas reuniones se delegaron tareas a los distintos miembros del equipo, las mismas que fueron plasmadas y detalladas en Microsoft Planner como lo muestra Anexo B) / Imagen 4. 

## Despliegue en Entorno de test Local 

### Requisitos Previos 
Antes de comenzar, asegúrate de tener instalados los siguientes componentes en tu máquina local: 
* Apache 2.4 (el mod_rewrite debe estar habilitado) 
* MySQL 15.1 
* PHP 8  
(también puede usarse un paquete de distribución como xampp, que instala todas las especificaciones antes mencionadas 
* Git (para clonar el repositorio) 

### Despliegue 
1. Descargar el sistema 
  * Ubicarse en la carpeta de salida del servidor (htdocs o www) 
  * Ejecutar git y clonar el repositorio 
[Repositorio - Proyecto de Votación](https://github.com/Calehudson/proyecto_vot.git) 

2. Importar la Base de Datos 
  * Abrir phpMyAdmin  
  * Crear una nueva base de datos (por ejemplo, bd_sistema). 
  * Importar el script de la base de datos desde la carpeta del proyecto: 
    - En phpMyAdmin, selecciona la base de datos creada. 
    - Seleccionar la pestaña Importar. 
    - Seleccionar el archivo SQL ubicado en proyecto_vot/BD/bdscript.sql. 
    - Presionar Continuar. 

3. Configuración del sistema 
  * Abrir el archivo app/Config/Database.php y modificar los siguientes campos con las características de la base de datos creada en el paso 2: 

> public $default = [  
> 'hostname' => ',  
> 'username' => ,  
> 'password' => '',  
> 'database' => , 
> 'port' => , 
> ]; 

Finalmente, para ejecutar el sistema se debe acceder a la dirección: 
[Link de ejecución](http://localhost/proyecto_vot) 

El sistema desplegará la pantalla inicial con el formulario de votación como lo muestra la Imagen 1. 

![https://github.com/Calehudson/proyecto_vot/blob/main/wiki-images/RFI-1_imagen1.jpg](Imagen 1)

Imagen 1. Pantalla inicial de la aplicación web de votación. 

## Planteamiento de la Arquitectura del Programa 

Durante la fase de diseño del sistema de votación, se evaluaron diferentes enfoques arquitectónicos para garantizar una estructura flexible y mantenible, decidiéndose a utilizar una arquitectura monolítica con el patrón MVC a través del framework CodeIgniter (PHP), con MySQL como base de datos y APACHE como servidor web. 

### VENTAJAS: 

1. Separación clara de responsabilidades: facilita mantenimiento y escalabilidad. 
2. Desarrollo modular y flexible dentro de la estructura monolítica. 
3. Permite una futura migración a microservicios si es necesario. 
4. Facilita el trabajo en equipo al dividir lógica, interfaz y datos en capas independientes. 
5. Reutilización de componentes: reduce redundancias en el código 
6. Escalabilidad dentro del entorno monolítico: facilita la integración de nuevas funcionalidades. 

## Justificación de elecciones  

Resumen de las elecciones tomadas para el Proyecto Operación Triunfo explicando los motivos de cada elección versus las demás opciones consideradas. 

* CodeIgniter: Ligero, rápido y eficiente para el desarrollo en PHP. 
* Scrum: Facilita la colaboración en equipos pequeños y permite adaptación a cambios. 
* GitHub y Microsoft: Herramienta robusta para versionado de código y colaboración. 
* Apache: Ofrece una mayor facilidad de configuración y compatibilidad con entornos de desarrollo además de su integración nativa con el lenguaje PHP. 
* MySQL: Base de datos robusta y ampliamente utilizada, con alto rendimiento en consultas SQL y compatibilidad con CodeIgniter. 
* Arquitectura Monolítica: Simplifica el desarrollo y mantenimiento del sistema, facilitando el despliegue y reduciendo la sobrecarga operativa en equipos pequeños. 

## Anexos de evidencias 
 
Se adjunta listado de evidencias donde se muestra las pruebas de las elecciones realizadas en conjunto por todos los miembros del equipo. 
[Repositorio GitHub](https://github.com/Calehudson/proyecto_vot)  

* Se realizó un ADR por cada tecnología elegida para el presente proyecto, el enlace directo a los ADR se adjunta a continuación. 
[Wiki GitHub](https://github.com/Calehudson/proyecto_vot.wiki.git)
 
* Código de la aplicación web de votación se puede encontrar en el siguiente enlace. 
[Aplicación Web](https://github.com/Calehudson/proyecto_vot/tree/main)  

* Imágenes:

![https://github.com/Calehudson/proyecto_vot/blob/main/wiki-images/RFI-1_imagen2.jpg](Imagen 2)
Imagen 2. Carpeta de ADRs en GitHub 

![https://github.com/Calehudson/proyecto_vot/blob/main/wiki-images/RFI-1_imagen3.jpg](Imagen 3)
Imagen 3. Fichero del Despliegue del Sistema de votación

![https://github.com/Calehudson/proyecto_vot/blob/main/wiki-images/RFI-1_imagen4.jpg](Imagen 4)
Imagen 4. Asignación de tareas con Planner en Teams

![https://github.com/Calehudson/proyecto_vot/blob/main/wiki-images/RFI-1_imagen5.jpg](Imagen 5)
Imagen 5. Reuniones a través de Microsoft Teams. 

![https://github.com/Calehudson/proyecto_vot/blob/main/wiki-images/RFI-1_imagen6.jpg](Imagen 6)
Imagen 6. Trabajos compartidos. 

![https://github.com/Calehudson/proyecto_vot/blob/main/wiki-images/RFI-1_imagen7.jpg](Imagen 7)
Imagen 7. Grabación de reuniones realizadas 