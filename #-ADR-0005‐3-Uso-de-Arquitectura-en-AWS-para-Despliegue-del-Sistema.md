

## 📌 Contexto

A medida que el sistema de votación OT ha evolucionado hacia una arquitectura de microservicios, surge la necesidad de garantizar que dicha arquitectura sea **escalable, robusta, segura y fácilmente desplegable en entornos reales**.

Para ello, se ha optado por adoptar **AWS (Amazon Web Services)** como plataforma de despliegue, aprovechando sus servicios gestionados y su compatibilidad con infraestructura como código mediante Terraform.

---

## 🧠 Decisión

El sistema será desplegado en AWS utilizando los siguientes componentes clave:

- **VPC, Subnets y Security Groups**: para aislamiento de red y control de acceso.
- **ECS con Fargate**: para ejecutar los contenedores Docker de los microservicios sin necesidad de administrar servidores.
- **RDS MySQL**: como base de datos relacional gestionada.
- **ALB (Application Load Balancer)**: para distribuir el tráfico entre frontend, API Gateway (Kong) y microservicios.
- **S3 + DynamoDB**: como backend para Terraform.
- **Systems Manager + EC2 Bastión**: para administración segura del entorno sin exponer puertos.

---

## 🛠️ Opciones Consideradas

### 1. Despliegue local con Docker
- ✅ Rápido para pruebas
- ❌ No representa un entorno real
- ❌ No escalable ni resiliente
- ❌ No permite pruebas en nube, balanceo ni monitoreo real

### 2. Despliegue en VPS (Virtual Private Server)
- ✅ Económico
- ❌ Necesita gestión manual de infraestructura
- ❌ No compatible con Fargate, Terraform ni escalado automático

### 3. Despliegue en AWS (Decisión final)
- ✅ Compatible con Fargate, CI/CD y escalado
- ✅ Servicios gestionados que reducen sobrecarga operativa
- ✅ Integración directa con GitHub Actions, S3, RDS, ECR, etc.
- ❌ Curva de aprendizaje de servicios AWS y coste asociado

---

## 📈 Consecuencias

### ✅ Ventajas
- Permite automatizar despliegues desde Terraform.
- El sistema es escalable horizontalmente (ECS) y tiene alta disponibilidad (RDS Multi-AZ).
- Entorno seguro con control de acceso a nivel de red (SG + VPC).
- Despliegue reproducible con backend remoto y bloqueo en Terraform (S3 + DynamoDB).
- Permite demostraciones reales del sistema desde la nube.

### ❌ Desventajas
- Requiere mayor conocimiento de AWS y configuración inicial.
- Coste económico (aunque controlado con instancias pequeñas y escalado bajo demanda).
- Necesidad de manejar credenciales de acceso con buenas prácticas (ej. Secrets Manager o parámetros en SSM).

---

## 🔧 Estrategia de Mitigación

- Uso de **Terraform** como herramienta de infraestructura como código.
- Gestión de estado con backend en **S3** y locks en **DynamoDB**.
- Uso de **CloudShell** para ejecutar comandos desde la nube sin configuración local.
- Separación por entornos (`dev`, `staging`, `prod`) en carpetas de configuración.
- Control de costos con instancias mínimas (`t3.micro`) y solo encendido para demostraciones.

---

## 🧪 Validación y Resultados

- La infraestructura fue desplegada exitosamente desde AWS CloudShell.
- Las tareas ECS corren en Fargate sin errores, balanceadas por ALB.
- La base de datos MySQL en RDS es accesible únicamente desde los servicios internos.
- Terraform permite actualizar y revertir cambios de forma segura.
- Todas las imágenes Docker se gestionan vía Amazon ECR.

---

## 📄 Notas Finales

Esta decisión fortalece la arquitectura del sistema con una base **cloud-native**, compatible con escalado, CI/CD, seguridad por capas y pruebas reales.  
Si bien implica más esfuerzo inicial, sienta las bases para un despliegue profesional y mantenible a largo plazo.
