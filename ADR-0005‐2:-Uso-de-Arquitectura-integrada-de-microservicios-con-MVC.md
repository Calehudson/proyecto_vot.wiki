# ADR 0005-2: Uso de Arquitectura Integrada de Microservicios con MVC

## 📌 Contexto

Durante la evolución del sistema de votación OT, se evaluó la necesidad de una arquitectura más escalable y distribuida que permita un desarrollo modular, despliegue independiente de funcionalidades y una mejor preparación para ambientes cloud como AWS.

La arquitectura monolítica anterior, aunque funcional, presentaba limitaciones en escalabilidad, despliegue independiente y resiliencia del sistema. Por ello, se decidió migrar hacia una **arquitectura de microservicios**, manteniendo el patrón **Modelo-Vista-Controlador (MVC)** dentro de cada servicio para conservar claridad y estructura del código.

---

## 🧠 Decisión

El sistema será rediseñado bajo una **arquitectura de microservicios integrados con MVC**, donde cada microservicio será responsable de un dominio funcional específico (usuarios, votos, resultados, participantes, autenticación, etc.) y se comunicará con los demás mediante API REST.

Cada servicio estará contenerizado con Docker y desplegado en la nube usando **AWS ECS**, con las imágenes alojadas en **Amazon ECR**. El balanceo de carga y la seguridad serán gestionados a través de un **API Gateway (Kong)** y tokens **JWT**.

---

## 🛠️ Opciones Consideradas

### 1. Arquitectura Monolítica con MVC (anterior)
- ✅ Simple de implementar  
- ❌ Difícil de escalar  
- ❌ Despliegue único para todo el sistema  
- ❌ Dificultad para mantener y aislar errores  

### 2. Arquitectura de Microservicios + MVC (Decisión actual)
- ✅ Separación de responsabilidades aún más clara  
- ✅ Despliegue independiente de cada servicio  
- ✅ Escalabilidad por componentes críticos  
- ✅ Integración sencilla con contenedores y AWS  
- ✅ Posibilidad de tener equipos distintos por microservicio  
- ❌ Aumenta la complejidad inicial de infraestructura  
- ❌ Requiere comunicación entre servicios y monitoreo distribuido  

---

## 📈 Consecuencias

### ✅ Ventajas
- Escalabilidad horizontal (escalado selectivo de servicios).
- Despliegue independiente por microservicio.
- Aislamiento de errores.
- Integración con pipelines CI/CD.
- Compatibilidad con arquitecturas cloud nativas (AWS).

### ❌ Desventajas
- Mayor complejidad inicial (orquestación, comunicación, seguridad).
- Requiere conocimiento y configuración de servicios cloud.
- Necesidad de monitoreo distribuido y herramientas de logging centralizado.

---

## 🔧 Estrategia de Mitigación

- Uso de **contenedores Docker** para estandarizar entornos.
- Despliegue automatizado con **ECS + EC2** desde imágenes alojadas en **ECR**.
- Comunicación gestionada por **Kong API Gateway** con validación JWT.
- Uso de **MVC modular** por microservicio para facilitar mantenibilidad.
- Monitoreo y trazabilidad mediante **CloudWatch Logs** y plugins HTTP LOG.
- Pipelines CI/CD con **GitHub Actions** para pruebas, construcción y despliegue.

---

## 📄 Notas Finales

Este cambio permite pasar de una arquitectura funcional pero limitada a una **infraestructura moderna y escalable**, alineada con buenas prácticas DevOps y cloud.  
El patrón MVC se mantiene por su claridad y adaptabilidad, permitiendo además **reutilizar código existente** y facilitar el desarrollo colaborativo.

