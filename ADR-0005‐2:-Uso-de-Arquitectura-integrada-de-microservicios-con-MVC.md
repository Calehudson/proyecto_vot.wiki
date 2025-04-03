## 📌 Contexto

Durante la evolución del sistema de votación OT, se identificaron las limitaciones de la arquitectura monolítica inicial en términos de escalabilidad, mantenibilidad y despliegue independiente.

Por ello, se planteó una nueva arquitectura basada en **microservicios**, manteniendo el patrón **Modelo-Vista-Controlador (MVC)** en cada servicio. Esta decisión busca modularizar el sistema, mejorar la separación de responsabilidades y permitir una evolución más flexible del proyecto.

---

## 🧠 Decisión

El sistema será refactorizado hacia una **arquitectura de microservicios con MVC**, donde:

- Cada microservicio gestiona un dominio específico (usuarios, votos, resultados, autenticación, etc.).
- Cada microservicio está construido siguiendo el patrón MVC para mantener claridad estructural y separación de lógica.
- La comunicación entre servicios se realizará mediante **API REST**.
- La infraestructura podrá ejecutarse localmente con Docker y está pensada para facilitar una futura migración a entornos en la nube.

---

## 🛠️ Opciones Consideradas

### 1. Arquitectura Monolítica con MVC (anterior)
- ✅ Simple de implementar
- ❌ Difícil de escalar por partes
- ❌ El sistema completo se ve afectado por errores individuales
- ❌ Despliegue conjunto de todo el sistema

### 2. Microservicios + MVC (Decisión actual)
- ✅ Mejor separación de responsabilidades
- ✅ Cada componente se puede desarrollar, probar y desplegar por separado
- ✅ Se adapta mejor al trabajo en equipo distribuido
- ✅ Facilita pruebas y mantenimiento por módulos
- ❌ Mayor complejidad técnica en la comunicación entre servicios
- ❌ Necesita herramientas adicionales para orquestación, monitoreo y trazabilidad

---

## 📈 Consecuencias

### ✅ Ventajas
- Permite escalar servicios de forma independiente.
- Cada microservicio tiene su propia lógica MVC, manteniendo buena organización.
- Facilita pruebas unitarias, integración continua y despliegue independiente.
- Permite que distintos desarrolladores trabajen en servicios diferentes sin conflictos.

### ❌ Desventajas
- Requiere configuración adicional para que los servicios se comuniquen correctamente.
- Aumenta la complejidad técnica, sobre todo en entornos de desarrollo local.
- Introduce nuevos retos como manejo de errores distribuidos o sincronización de datos.

---

## 🔧 Estrategia de Mitigación

- Uso de **contenedores Docker** para facilitar la ejecución local de múltiples servicios.
- Definición clara de contratos API entre servicios.
- Organización de los microservicios en repositorios bien documentados.
- Documentación interna del patrón MVC aplicado en cada servicio.
- Posibilidad futura de orquestar los servicios con herramientas como Docker Compose o Kubernetes.

---

## 📄 Notas Finales

Este cambio marca un paso clave en la evolución del sistema, pasando de una estructura monolítica simple a una **arquitectura modular basada en microservicios**, conservando las ventajas del patrón MVC.  
No implica aún el despliegue en nube, pero sienta las bases para ello en el futuro.

