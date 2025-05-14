# Análisis y diseño

El despliegue de la aplicación se abordó desde una perspectiva de infraestructura, dividiendo el trabajo en dos fases:

## Objetivo 1: Despliegue monolítico en EC2

- Se creó una instancia EC2.
- Se instaló Docker y Docker Compose.
- Se configuró NGINX como proxy inverso.
- Se gestionó un dominio personalizado con .Tech 
- Se gestionó certificado SSL con Let’s Encrypt.
- Se creó una AMI base de la instancia E2C que se tenia, para usar en el escalamiento posterior.

## Objetivo 2: Escalamiento en la nube

- Se configuró un Application Load Balancer que reparte tráfico entre instancias EC2.
- Se creó un Launch Template basado en la AMI.
- Se habilitó Auto Scaling para escalar horizontalmente según carga de CPU.
- Se migró la base de datos de SQLite a Amazon RDS que utiliza MySQL.
- Se conectó un volumen compartido Amazon EFS para servir archivos estáticos entre instancias.

---

## Consideraciones de diseño

- **Alta Disponibilidad**: Gracias al uso de ALB y Auto Scaling, se garantiza que haya siempre al menos una instancia disponible.
- **Separación de recursos**: La base de datos y archivos estáticos están desacoplados de las instancias de aplicación.
- **Seguridad**: Certificados SSL y grupos de seguridad estrictos limitan el tráfico permitido.

---

## Arquitectura Inicial – Objetivo 1

+------------+
|   Cliente  |
+------------+
      |
      v
+------------+
|   NGINX    |   ← Proxy inverso + SSL
+------------+
      |
      v
+----------------------+
| Docker (Flask App)   |
| Docker (MySQL local) |
+----------------------+
      |
      v
+------------------+
|  Disco Local EC2 |
+------------------+

## Arquitectura Final – Escalamiento en AWS

                      +-----------+
                      |  Cliente  |
                      +-----------+
                            |
                            v
                +--------------------------+
                | Application Load Balancer|
                +--------------------------+
                      /            \
                     /              \
          +----------------+  +----------------+
          |   EC2 Instancia|  |   EC2 Instancia|
          |   (Docker App) |  |   (Docker App) |
          +----------------+  +----------------+   
                |   \               /   |
                |    \             /    |
                v     v           v     v
            +-----------------------------+
            |         EFS (archivos)      |
            +-----------------------------+

                      |
                      v
               +---------------+
               |     RDS       |
               |   (MySQL)     |
               +---------------+

