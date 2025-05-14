# Home

Este proyecto documenta el proceso de despliegue y escalado en la nube de una aplicación monolítica tipo e-commerce, utilizando servicios de Amazon Web Services (AWS). El objetivo principal es asegurar la disponibilidad, escalabilidad y buena práctica en la infraestructura de la aplicación sin modificar su lógica interna.

##  Integrantes
* Camilo Córdoba
* Juan Esteban Garcia
* Nicolas Peña
* Verónica Zapata

---

## Objetivos

1. **Despliegue Monolítico**  
   Desplegar la aplicación en una máquina virtual EC2, con dominio propio, certificado SSL, y NGINX como proxy inverso.

2. **Escalamiento en la nube**  
   Escalar la aplicación utilizando Auto Scaling Groups, Balanceador de Carga (ALB), Base de datos administrada (RDS), y almacenamiento compartido (EFS) para soportar múltiples instancias.

---

## Tecnologías Utilizadas

- **Amazon EC2** – Máquinas virtuales en la nube
- **Amazon RDS (MySQL)** – Base de datos relacional administrada
- **Amazon EFS** – Sistema de archivos compartido
- **ALB (Application Load Balancer)** – Distribución de tráfico a múltiples instancias
- **Docker / Docker Compose** – Contenedores para la aplicación
- **NGINX** – Proxy inverso y gestión de HTTPS
- **get.tech** – Certificados SSL gratuitos
- **Route 53** – Gestión de DNS y dominio
- **.TECH** – Obtencion de dominio 

