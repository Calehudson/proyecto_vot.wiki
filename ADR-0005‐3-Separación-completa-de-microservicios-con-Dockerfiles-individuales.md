## 📌 Contexto

Durante la evolución de la arquitectura de microservicios para el sistema de votación OT, se identificó que si bien la primera aproximación (ADR 0005‐2) resolvía la modularización lógica usando el patrón MVC por microservicio, la estructura aún mantenía un **acoplamiento técnico** entre servicios a través de una única imagen Docker (contenedor Apache compartido). Esto limitaba las posibilidades de despliegue distribuido y dificultaba la preparación del sistema para entornos de nube.

La necesidad de migrar el sistema a AWS y separar los servicios en contenedores completamente independientes llevó a una **reestructuración física y de despliegue**, donde cada microservicio cuenta ahora con su propio `Dockerfile` y se ejecuta como un contenedor aislado.

---

## 🧠 Decisión

La arquitectura fue reestructurada para que **cada microservicio sea completamente desacoplado**, con su propia infraestructura y lógica de construcción. Las principales características de esta nueva decisión incluyen:

- Cada microservicio (autenticación, votaciones, participantes, frontend, etc.) cuenta con su **propio `Dockerfile`** y contexto de construcción.
- Se elimina la dependencia del contenedor Apache como nodo central.
- La **infraestructura ahora se gestiona desde un `docker-compose.yml` unificado o individual por microservicio**, permitiendo mayor flexibilidad en despliegue.
- La integración se gestiona mediante un **API Gateway (Kong)** que enruta las peticiones REST entre servicios.

---

## 🛠️ Opciones Consideradas

### 1. Estructura anterior con Apache como proxy contenedor
- ✅ Más simple para desarrollo local  
- ❌ Difícil de trasladar a entornos en la nube  
- ❌ Acoplamiento físico entre servicios

### 2. Separación total de servicios (Decisión actual)
- ✅ Permite despliegue independiente de cada microservicio  
- ✅ Facilita la escalabilidad horizontal  
- ✅ Compatible con Kubernetes, AWS ECS/EKS y otros orquestadores  
- ❌ Mayor complejidad en la configuración de red y volúmenes  
- ❌ Cada microservicio requiere su propio mantenimiento de build  

---

## 📈 Consecuencias

### ✅ Ventajas
- Mejora el desacoplamiento y la portabilidad del sistema.
- Cada microservicio puede escalar de forma independiente y ser desplegado en distintas instancias.
- Permite integrarse de forma más sencilla con herramientas de CI/CD (p. ej. GitHub Actions, GitLab CI, etc.).
- Compatible con arquitecturas cloud-native.

### ❌ Desventajas
- Aumenta el número de archivos de configuración (`Dockerfile`, `.env`, `docker-compose.yml`, etc.).
- Requiere una mayor coordinación y control de versiones entre servicios.
- La depuración puede ser más compleja al distribuir los logs entre contenedores.

---

## 🔧 Estrategia de Mitigación

- Uso de **Kong como API Gateway** para simplificar la comunicación entre microservicios.
- Definición clara de los puertos, rutas y dependencias en archivos `docker-compose.yml`.
- Creación de documentación y plantillas estándar para los `Dockerfile` individuales.
- Uso de variables de entorno y archivos `.env` para centralizar configuraciones.
- Integración de herramientas como **Portainer** para la gestión visual de los contenedores en entornos de prueba.

---

## 📄 Notas Finales

Esta evolución en la arquitectura permite escalar el sistema de votación OT hacia entornos más robustos como AWS, respetando los principios de microservicios y siguiendo un enfoque cloud-ready. Cada servicio es ahora autónomo en construcción y despliegue, manteniendo la lógica MVC en su interior, pero preparado para funcionar sin dependencias físicas entre sí.

Esta decisión refuerza la visión de un sistema distribuido, resiliente y escalable, sentando bases firmes para la orquestación con Kubernetes o su publicación en contenedores gestionados en la nube.
