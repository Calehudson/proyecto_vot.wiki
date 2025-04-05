# RFI II -- PROYECTO DE VOTACIÓN OT

**Pertenece a**: Jesús Cedeño, Melany Herrera, Carlos León, Nawel Terha.

El presente informe detalla la arquitectura, metodologías, microservicios, comunicación, despliegue y seguridad del sistema de votación OT. La solución se basa en microservicios desacoplados, integración continua y una arquitectura flexible para garantizar escalabilidad, seguridad y rendimiento.

---

## Metodología y Buenas Prácticas

Las metodologías y buenas prácticas se dividen en dos niveles: de arquitectura y de desarrollo, a continuación, se desarrollan cada una de ellas.

### Buenas Prácticas a Nivel de Infraestructura

Estas se enfocan en la estructura general del sistema, en cómo se comunican los componentes y la seguridad de la infraestructura.

| **Práctica**          | **Categoría**            | **Descripción**                                                                 |
|-----------------------|--------------------------|---------------------------------------------------------------------------------|
| KONG como API Gateway | Gestión de APIs y seguridad | Punto centralizado para gestionar y proteger peticiones a los servicios de backend con JWT. |
| Konga                 | Gestión de APIs          | Interfaz gráfica para administrar Kong.                                        |
| CORS                  | Seguridad y comunicación | Controla peticiones desde dominios externos.                                  |
| JWT                   | Seguridad y autenticación| Mecanismo de autenticación/autorización mediante tokens.                      |
| Auditoría con HTTP LOG| Monitoreo y auditoría    | Registra logs de acceso y uso de APIs desde Kong.                             |
| Apache como proxy inverso | Infraestructura y rendimiento | Redirige tráfico entre microservicios y mejora rendimiento.               |

### Buenas Prácticas a Nivel de Desarrollo

Estas prácticas se enfocan en la calidad del código, su organización y la seguridad a nivel del desarrollo en el uso del framework.

| **Práctica**         | **Categoría**          | **Descripción**                                              |
|----------------------|------------------------|--------------------------------------------------------------|
| Estructura en CodeIgniter | Organización y mantenibilidad | Uso del patrón MVC.                                     |
| Uso de DTOs y Entidades | Organización y escalabilidad | Separación de datos y lógica de negocio.                |
| Uso de .env          | Seguridad y portabilidad | Evita credenciales hardcodeadas en el código.            |
| Manejo de logs y errores | Monitoreo y depuración | Registro de eventos en archivos log.                     |
| Github Actions       | Integración continua    | Automatiza construcción, pruebas y despliegue con Docker. |

---

## Microservicios del Sistema

El sistema está basado en una arquitectura de microservicios y se compone de los siguientes: 

1. **Microservicio de Gestión de Participantes**  
   - Administra datos de participantes del concurso.

2. **Microservicio de Votación y Gestión de Resultados**  
   - Maneja el registro de votos y muestra resultados en tiempo real.

3. **Microservicio de Logeo**  
   - Autenticación de usuarios (administradores y usuarios normales).

4. **Interfaz de Usuario (Frontend)**  
   - Permite votar y visualizar resultados mediante una interfaz gráfica.

---

## Funcionalidad de los Microservicios

### Microservicio de Gestión de Participantes
- Consulta información personal de participantes.

### Microservicio de Votación y Gestión de Resultados
- Registra votos.
- Consulta número de votos obtenidos por cada participante. 
- Consulta el porcentaje de votos por participante.
- Histórico de votos y borrado de registros.

### Microservicio de Logeo
- Autenticación/autorización de usuarios mediante tokens JWT.

### Interfaz de Usuario
- Muestra candidatos y resultados en tiempo real.
- Permite emitir votos y acceder al sistema.
- Presenta los resultados de manera visual y en tiempo real.
- Presenta el listado de votos emitidos.


---

## Arquitectura de la Solución

La solución sigue el patrón de microservicios, donde cada funcionalidad principal está separada en tres microservicios independientes, los cuales son consumidos por un frontend a través de un API Gateway (Kong). Esto permite:
* Escalabilidad: Cada microservicio puede escalarse de manera independiente.
* Mantenibilidad: Los cambios en un microservicio no afectan a los demás.
* Seguridad: Se utiliza autenticación JWT y auditoría con HTTP Log en Kong.

El siguiente diagrama muestra la arquitectura que sigue el presente desarrollo.

![](./wiki-images/RFI-2_imagen1.jpg)

### Componentes clave
#### API Gateway (Kong)

* Kong actúa como punto único de entrada para el frontend y cualquier otra aplicación cliente.
* Se ha configurado con una base de datos propia en PostgreSQL, donde almacena todas sus configuraciones.
* Autenticación con JWT: Implementa seguridad mediante JSON Web Tokens (JWT) para controlar el acceso a las APIs.
* Logging con HTTP Log: Registra las solicitudes entrantes y salientes para auditoría y monitoreo.

#### Proxy Inverso (Apache) 

* Apache actúa como proxy inverso para manejar las peticiones entre Kong y los microservicios.
* Redirige las solicitudes a los microservicios adecuados.
* Optimiza el rendimiento al distribuir las peticiones y evitar configuraciones de CORS innecesarias en los microservicios.
* Añade una capa extra de seguridad, ocultando la infraestructura interna.


#### Frontend

* Se trata de una aplicación separada que consume las APIs expuestas por Kong.
* Se comunica con los microservicios a través de solicitudes HTTP

#### Microservicios 

Los tres microservicios implementan APIs RESTful y manejan la lógica del sistema. Todos se desarrollaron usando CodeIgniter y comparten una base de datos relacional en MySQL.
Cada microservicio tiene una responsabilidad específica:

  - `ms-logeo`: Autenticación y autorización de usuarios.
  - `ms-participantes`: Gestión la información de los artistas participantes en la votación.
  - `ms-votaciones`: Registro y consulta de votos.

Cada uno de estos microservicios:
* Expone endpoints RESTful accesibles a través del API Gateway.
* Interactúa con la base de datos MySQL para almacenar y recuperar datos.
* Está protegido por autenticación JWT a nivel de API.

#### Bases de Datos

  - PostgreSQL (para Kong): Kong almacena su configuración en PostgreSQL.
  - MySQL (datos de microservicios): Los tres microservicios almacenan y consultan datos en MySQL.
  - La separación de bases de datos mejora el rendimiento y la seguridad.


---

## Comunicación entre Microservicios

Los microservicios no se comunican directamente entre sí. En su lugar, utilizan un esquema de comunicación basado en solicitudes HTTP a través de Apache y Kong.

**Flujo de comunicación:**

1. Cliente → Kong (valida JWT).
2. Kong → Apache (proxy inverso).
3. Apache → Microservicio correspondiente.
4. Microservicio procesa solicitud y devuelve respuesta.

---

## Despliegue en Entorno Local

El despliegue del sistema en un entorno de test local se realiza utilizando Docker y Docker Compose para levantar todos los servicios de manera coordinada. En este entorno, se configuran Kong, Apache, MySQL, y los microservicios en CodeIgniter para que funcionen de manera similar a un entorno de producción, pero con configuraciones específicas para pruebas.
Antes de desplegar el sistema localmente, se debe tener instalados los siguientes programas:

**Requisitos**:
- Docker
- Docker Compose
- Git

**Pasos**:
1. Clonar repositorio:
   ```bash
   git clone https://github.com/Calehudson/proyecto_vot.git
2. Crear y configurar el archivo .env con las características propias del servidor local.
3. Iniciar los contenedores con el siguiente comando de Docker Compose:
    ```bash
    docker-compose up -d
4. Verificar que los contenedores están corriendo con el siguiente comando:
    ```bash
    docker ps

---

## Pruebas de Funcionalidad

Una vez levantados los contenedores, se puede verificar la funcionalidad accediendo al entorno principal con:
```bash
curl http://localhost:8000
```

Esto también se puede realizar probando la conectividad de cada microservicio:

```bash
curl http://localhost:8000/api/microservice1
curl http://localhost:8000/api/microservice2
curl http://localhost:8000/api/microservice3
```

---

## Autenticación, Autorización y Auditoría del sistema

La autenticación, autorización y auditoría del sistema se manejan de manera centralizada a través de **Kong API Gateway** utilizando **JWT (JSON Web Token)** para autenticación y autorización, y **HTTP Log** para auditoría.

Cada componente cumple un papel específico en la seguridad y monitoreo del sistema como se explica a continuación.

### Autenticación

La autenticación en el sistema se realiza mediante **JWT (JSON Web Token)**, gestionado por **Kong** y el microservicio de autenticación (`ms-logeo`).

#### Flujo de autenticación (Login con JWT)

1. El usuario envía sus credenciales (usuario y contraseña) al microservicio de autenticación (`ms-logeo`).
2. `ms-logeo` valida las credenciales en la base de datos MySQL.
3. Si las credenciales son correctas, el microservicio genera un JWT firmado con una clave secreta y lo devuelve al usuario.
4. El usuario almacena el JWT en su cliente.
5. En cada solicitud posterior, el usuario envía el JWT en el encabezado de la petición.
6. Kong verifica la validez del JWT antes de permitir el acceso a los microservicios protegidos.

### Autorización

El proceso de autorización ocurre en dos niveles:

- **En Kong**: usando listas de control de acceso (ACL) y JWT para restringir los usuarios que pueden acceder a ciertos recursos. Solo los usuarios con el rol correcto pueden acceder a los recursos protegidos.
- **En el microservicio `ms-logeo`**: aquí se define qué permisos tiene cada usuario, validando el rol del usuario antes de procesar una solicitud.

### Auditoría

Para garantizar la trazabilidad de las acciones en el sistema, Kong registra todas las solicitudes entrantes y salientes usando **HTTP Log**.

#### Flujo de auditoría en Kong

1. Cada vez que un usuario realiza una acción, Kong almacena un registro de la solicitud en un servidor de logs.
2. La información registrada incluye:
   - Usuario que hizo la solicitud (extraído del JWT).
   - Endpoint accedido.
   - Fecha y hora de la solicitud.
   - Dirección IP del usuario.
   - Código de respuesta del servidor.

---

## Solución escalable y elástica

La solución implementada es escalable y elástica porque está basada en una **arquitectura de microservicios** y usa tecnologías como **Kong**, **Apache**, **Docker** y **MySQL**, lo que permite distribuir la carga, balancear el tráfico y ajustar los recursos según la demanda.

A continuación, se explican los factores que garantizan la escalabilidad y elasticidad del sistema.

### Escalabilidad

#### Uso de Kong como API Gateway

- Permite balanceo de carga: puede distribuir solicitudes entre múltiples instancias de los microservicios.
- Optimización del tráfico: gestiona caché, compresión y limitación de solicitudes (*Rate Limiting*).
- Seguridad centralizada: al manejar JWT y autenticación en Kong, los microservicios no se sobrecargan con validaciones.

#### Arquitectura basada en Microservicios

- Cada microservicio está diseñado para ser independiente y escalar de forma individual.
- Si un microservicio recibe más tráfico, se pueden replicar más instancias sin afectar a los demás.

#### Apache como Proxy Inverso

- Redirige y balancea el tráfico entre los microservicios alojados en CodeIgniter.
- Puede configurarse para manejar múltiples instancias de un mismo microservicio.

#### Uso de Docker

- Permite desplegar y escalar los servicios rápidamente sin preocuparse por dependencias del sistema.
- Cada servicio puede ejecutarse bajo Apache, facilitando la administración de recursos.

### Elasticidad

#### Escalado Automático con Docker y Apache

- Se pueden aumentar o reducir instancias de microservicios según la carga de tráfico.
- Con Docker Compose, se pueden agregar más contenedores automáticamente.

#### Balanceo de Carga en Kong

- Distribuye el tráfico automáticamente entre múltiples instancias de un microservicio si hay alta demanda.
- Si un servicio está saturado, Kong puede redirigir a otra instancia activa.
