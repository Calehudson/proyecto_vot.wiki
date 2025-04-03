📌 Contexto
Durante la evolución del sistema de votación OT, se evaluó la necesidad de una arquitectura más escalable y distribuida que permita un desarrollo modular, despliegue independiente de funcionalidades y una mejor preparación para ambientes cloud (como AWS).

La arquitectura monolítica anterior, aunque funcional, presentaba limitaciones en escalabilidad, despliegue independiente y resiliencia del sistema. Por ello, se decidió migrar hacia una arquitectura de microservicios, manteniendo el patrón Modelo-Vista-Controlador (MVC) dentro de cada servicio para conservar claridad y estructura del código.

🧠 Decisión
El sistema será rediseñado bajo una arquitectura de microservicios integrados con MVC, donde cada microservicio será responsable de un dominio funcional específico (usuarios, votos, resultados, participantes, autenticación, etc.) y se comunicará con los demás mediante API REST.

Cada servicio estará contenerizado con Docker y desplegado en la nube usando AWS ECS (Elastic Container Service), con las imágenes alojadas en Amazon ECR. El balanceo de carga y la seguridad serán gestionados a través de un API Gateway (Kong) y JWT.

🛠️ Opciones Consideradas
1. Monolito MVC (anterior)
✅ Simple de implementar
❌ Difícil de escalar
❌ Despliegue único para todo el sistema
❌ Dificultad para mantener y aislar errores

2. Microservicios + MVC (Decisión actual)
✅ Separación de responsabilidades aún más clara
✅ Despliegue independiente de cada servicio
✅ Escalabilidad por componentes críticos
✅ Integración sencilla con contenedores y AWS
✅ Posibilidad de tener equipos distintos por microservicio
❌ Aumenta la complejidad inicial de infraestructura
❌ Requiere sistemas de comunicación y orquestación (API Gateway, monitoreo, logs, etc.)

📈 Consecuencias
✅ Ventajas
Escalabilidad horizontal: puedes escalar solo los servicios necesarios (por ejemplo, votación en hora punta).

Despliegue independiente: actualizaciones sin afectar el sistema completo.

Aislamiento de errores: fallos en un servicio no caen todo el sistema.

Facilita DevOps y CI/CD: cada servicio puede tener su pipeline de integración y entrega.

Prepara al sistema para entornos cloud como AWS.

❌ Desventajas
Mayor complejidad inicial (infraestructura, comunicación entre servicios, redes).

Monitorización distribuida: se requiere buena gestión de logs, trazas y errores.

Curva de aprendizaje más pronunciada en comparación con un monolito tradicional.

🔧 Estrategia de Mitigación
Uso de contenedores Docker para aislar y estandarizar cada microservicio.

Orquestación a través de AWS ECS (con EC2) para facilitar despliegue y escalabilidad.

Comunicación a través de API REST, gestionada por Kong API Gateway.

Módulos MVC independientes por microservicio para mantener claridad de estructura y facilitar mantenibilidad.

Monitoreo centralizado con CloudWatch y registros de auditoría a través de HTTP LOG.

CI/CD automatizado con GitHub Actions para construcción, pruebas y despliegue de cada microservicio.

📄 Notas Adicionales
Este cambio permite al equipo pasar de una arquitectura inicial funcional pero limitada a una más escalable, elástica y moderna, alineada con las buenas prácticas de la industria actual.
El patrón MVC se mantiene para no perder estructura lógica y facilitar la migración de código existente.