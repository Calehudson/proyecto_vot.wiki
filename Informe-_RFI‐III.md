# RFI III - PROYECTO DE VOTACIÓN OT

**Pertenece a:** Jesús Cedeño, Melany Herrera, Carlos León, Nawel Terha.

El presente informe presenta los procesos y herramientas utilizadas para integración continua (CI), junto con la arquitectura desplegada en AWS. En este se detalla las etapas del flujo de CI, que incluye la validación de la infraestructura mediante Terraform. Además, se muestra la arquitectura basada en una VPC con subnets públicas y privadas, balanceadores de carga (ALB) para la distribución del tráfico, y mecanismos de acceso seguro a recursos como RDS MySQL, permitiendo que el proyecto de votación sea seguro y escalable.

---
## Proceso de CI

El flujo de Integración Continua (CI) en el proyecto consta de estas fases:

1. **Validación de infraestructura**

    a. Cada vez que se realiza cambios en la carpeta `infra/`, se debe ejecutar **desde AWS CloudShell**:
    
    ```bash
    terraform init
    terraform plan -var-file="terraform.tfvars"
    # Revisión manual del plan en consola
    terraform apply -var-file="terraform.tfvars"
    ```
    
    b. Esto garantiza que cualquier cambio en la red, subnets, seguridad, ECS, RDS, etc., esté siempre versionado y validado antes de aplicarlo.

2. **Build & Test de código**

    a. En cada microservicio (`ms-logeo`, `ms-participantes`, `ms-votaciones`) y en el frontend:
    
    - **Linters** (p. ej. ESLint para JS, Flake8 para Python)
    - **Tests unitarios** y de integración (Jest, pytest...)
    - **Descarga de imágenes** desde Docker Hub.
    - **Escaneo de seguridad** de la imagen (Trivy o ECR image scanning).

3. **Publicación de imágenes**

    a. Tras pasar tests y scans, se etiqueta la imagen con el tag adecuado (`dev`, `staging`, `latest`, o semver) y se hace **push** a **Amazon ECR**.

4. **Despliegue de aplicación**

    a. Cuando las imágenes están en ECR, un **nuevo Terraform Apply** actualiza las **Task Definitions** de ECS para apuntar a la nueva etiqueta, y Fargate despliega un **rolling update** de las tareas.

---

## Herramientas CI

| **Herramientas**         | **Tipo de CI**          | **Descripción**                                                                 |
|--------------------------|-------------------------|---------------------------------------------------------------------------------|
| Git CLI (vía AWS CloudShell) | Control de versiones    | Se usa para clonar, subir cambios, etc.                                         |
| AWS CloudShell            | Terminal gestionado en la nube | Ejecución de script de terraform.                                              |
| Terraform (con backend S3 + DynamoDB) | Infraestructura como código (IaC) | Integración en CI para validación y planificación (`terraform plan`).          |
| Docker CLI                | Gestión de contenedores | Construye, descarga ("pull") y levanta imágenes desde Docker Hub.               |
| Amazon ECR                | Registro de contenedores | Almacena imágenes construidas para su despliegue.                              |
| ECR image scanning        | Escaneo de vulnerabilidades | Compara las bibliotecas y paquetes incluidos en la imagen con la lista CVE.    |

---

## Arquitectura en AWS

La solución se despliega en una VPC (`10.0.0.0/16`) con dos subnets públicas para Alta Disponibilidad:

![Imagen 1](./images/RFI-3_imagen1.jpg)

Imagen 1. Arquitectura AWS

- **ALB** escucha HTTP/80 → lo envía al **Frontend**.
- **ALB** escucha HTTP/8000 → lo envía a **Kong**.
- El **Frontend** llama a las APIs siempre a través de **Kong**, que enruta internamente a los microservicios por ruta:
  - `/login` → `ms-logeo`
  - `/participantes` → `ms-participantes`
  - `/votaciones` → `ms-votaciones`
- Todos los microservicios se conectan a **RDS MySQL** por el puerto 3306.
- La **EC2 Bastión** no expone puertos: se accede por **SSM Session Manager** como único punto de administración.
- **Terraform CLI** en CloudShell usa un backend en **S3** y locks en **DynamoDB** para versionar y aislar el estado.

---

## Servicios de AWS 

| **Tipo**            | **Servicio**               | **Función**                                                                 |
|----------------------|----------------------------|-----------------------------------------------------------------------------|
| RED                 | VPC                        | Proporciona un perímetro de red controlado.                                |
|                     | Subnets                    | Aíslan recursos según conectividad (públicas/privadas).                    |
|                     | Security Groups            | Controlan tráfico hacia/desde instancias.                                   |
| Balanceo            | Application Load Balancer  | Reparte tráfico entrante y realiza health-checks.                          |
| Containers          | ECS Fargate                | Ejecuta y escala contenedores automáticamente.                             |
|                     | ECR                        | Almacena imágenes de microservicios.                                       |
| Cómputo            | EC2 Bastión (SSM-only)     | Punto seguro de administración vía SSM.                                    |
| Base de datos       | RDS MySQL                  | Almacena datos de votaciones.                                              |
| IaC state backend   | S3 + DynamoDB              | Almacena estado de Terraform y gestiona locks.                             |
| Gestión remota      | Systems Manager (SSM)      | Administra instancias sin exponer puertos.                                 |

---
## Plan de despliegue

1. **Infraestructura**

   ```bash
   git pull origin main
   cd infra/environments/dev
   terraform init
   terraform plan -var-file="terraform.tfvars"
   terraform apply -var-file="terraform.tfvars"
Esto crea VPC, subnets, SG, ALB, ECS Cluster, RDS, Bastión, ECR,…

2. **Descarga de imágenes de los servicios en Docker Hub**

    • Al aplicar el terraform apply, se descargan las imágenes de los servicios almacenados en docker hub, para el despliegue en AWS.

3. **Rolling update**

    • Al hacer terraform apply, las Task Definitions se actualizan automáticamente para usar la nueva etiqueta :dev (o :latest) y Fargate levanta las tareas nuevas, bajando las anteriores sin downtime.

---
## Prueba del sistema desplegado

Estado de la infraestructura del sistema:

![Imagen 2](./images/RFI-3_imagen2.jpg)

Imagen 2. Cluster de Servicios en ECS

![Imagen 3](./images/RFI-3_imagen3.jpg)

Imagen 3. Balanceador de carga y agentes de escucha

Sistema desplegado:

![Imagen 4](./images/RFI-3_imagen4.jpg)

Imagen 4. Página de inicio del sistema

---
## Escalabilidad y Elasticidad

La solución es escalable gracias a:  

1. **Ajuste Horizontal:**  
   - Modificación de `desired_count` en ECS.  
   - Auto Scaling basado en métricas (CPU/RAM).  

2. **Arquitectura Serverless:**  
   - Fargate gestiona automáticamente el escalado de instancias.  

3. **Balanceo Inteligente:**  
   - ALB redistribuye tráfico y elimina tareas no saludables.  

4. **Alta Disponibilidad en RDS:**  
   - Multi-AZ para redundancia en múltiples zonas.  
   - Autoscaling de almacenamiento.  

5. **Despliegue Inmutable:**  
   - Rollback sencillo mediante versiones de Task Definitions.  
   - Soporte para estrategias Blue/Green.  

---
## Costes de la solución

Los costes mensuales estimados para los recursos en AWS son:

| **Recurso**                | **Cálculo**                                                                 | **Coste Mensual (USD)** |
|----------------------------|-----------------------------------------------------------------------------|-------------------------|
| ALB                        | `1 ALB × 0.0225 USD/hora × 730 horas`                                       | 16.43                  |
| RDS MySQL (t3.micro)       | `1 instancia × 0.017 USD/hora × 730 horas`                                  | 12.41                  |
| EC2 Bastión (t3.micro)     | `1 instancia × 0.0104 USD/hora × 730 horas`                                 | 7.59                   |
| S3 Standard (50 TB/mes)    | `50,000 GB × 0.023 USD/GB`                                                  | 1,150.00               |
| **Total Parcial**          |                                                                             | **1,186.43**           |

**Nota:** Los costos anteriores son ilustrativos. Para cálculos precisos, utilice:  
- [Calculadora AWS Fargate](https://calculator.aws/#/createCalculator/Fargate)  
- [Precios S3](https://aws.amazon.com/es/s3/pricing/)  
- [Precios DynamoDB](https://aws.amazon.com/es/dynamodb/pricing/)  


### Costos Operativos Diarios (Escenario Base)

| **Recurso**           | **Coste Diario (USD)** | **Coste Mensual (USD)** |
|-----------------------|------------------------|-------------------------|
| ECS Fargate           | 0.86                   | 25.8                    |
| VPC                   | 0.59                   | 17.7                    |
| EC2                   | 0.26                   | 7.8                     |
| Elastic Load Balancing| 0.16                   | 4.8                     |
| EC2 – Compute         | 0.14                   | 4.2                     |
| Otros                 | 0.11                   | 3.3                     |
| **Total**             | **2.12**               | **63.6**                |

![Imagen 5](./images/RFI-3_imagen5.jpg)

Imagen 5. Detalle de Costos AWS

### Costo de DynamoDB (Terraform Locks)

- **Modo de capacidad:** On-Demand (pago por operación).  
- **Operaciones/mes:** 30 ejecuciones de `terraform apply`:  
  - **WCU consumidos:** `30 × 2 (PutItem + DeleteItem) = 60`  
  - **Costo:** `(60 / 1,000,000) × 0.625 USD = 0.0000375 USD/mes`  




