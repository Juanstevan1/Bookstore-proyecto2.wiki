
Este manual describe el proceso de despliegue e infraestructura para una aplicación web monolítica basada en contenedores. Se divide en dos etapas principales: una inicial con una sola instancia EC2 y otra que incluye escalamiento horizontal y alta disponibilidad usando servicios de AWS como Auto Scaling, ALB, RDS y EFS.

---

## 1. Despliegue Inicial (Objetivo 1)

### 1.1 Lanzamiento de instancia EC2
Se creó una instancia EC2 utilizando Ubuntu como sistema operativo base. A esta instancia se le asociaron claves SSH para permitir el acceso remoto seguro y se configuró un grupo de seguridad con reglas que permiten tráfico HTTP, HTTPS y SSH.

### 1.2 Instalación del entorno de ejecución
Dentro de la instancia, se preparó el entorno necesario para ejecutar la aplicación. Esto incluyó la instalación de Docker y Docker Compose, con el fin de correr la aplicación en contenedores de forma organizada y replicable.

### 1.3 Configuración del servidor
Se utilizó NGINX como servidor proxy inverso para redirigir el tráfico web hacia la aplicación que corre en los contenedores. Esto también permitió habilitar la gestión del tráfico HTTPS y usar certificados SSL.

### 1.4 Asignación de dominio y configuración de HTTPS
Se apuntó un dominio personalizado hacia la IP pública de la instancia EC2. Luego, se generó un certificado SSL gratuito utilizando Certbot (Let's Encrypt) y se integró con NGINX para asegurar el sitio con HTTPS.

---

## 2. Escalamiento y Alta Disponibilidad (Objetivo 2)

### 2.1 Creación de sistema de archivos compartido (EFS)
Se implementó un sistema de archivos elástico (EFS) para compartir archivos entre múltiples instancias. Esto permite que los datos persistentes (como archivos estáticos) estén disponibles sin importar qué instancia atienda la solicitud.

### 2.2 Migración de base de datos a RDS
Dado que la aplicación usaba SQLite, se migró la base de datos a un motor MySQL administrado en Amazon RDS. Esto garantiza durabilidad, respaldo automático, alta disponibilidad y rendimiento escalable.

### 2.3 Creación de imagen personalizada (AMI)
Se generó una imagen del sistema (AMI) basada en la instancia EC2 ya configurada con la aplicación. Esta imagen se utilizó posteriormente como plantilla para lanzar nuevas instancias idénticas automáticamente.

### 2.4 Configuración de Launch Template
Se creó una plantilla de lanzamiento (Launch Template) utilizando la AMI generada. Esta plantilla define las características de las futuras instancias (tipo, red, seguridad, configuración al inicio, etc.).

### 2.5 Implementación de Application Load Balancer (ALB)
Se desplegó un balanceador de carga de aplicación (ALB) para distribuir el tráfico entrante entre múltiples instancias de forma equitativa. Además, se configuraron listeners HTTP y HTTPS y se integró con el grupo de destino (Target Group).

### 2.6 Creación del Auto Scaling Group (ASG)
Se configuró un grupo de autoescalado que lanza automáticamente nuevas instancias basadas en la plantilla definida. El ASG permite escalar horizontalmente en función del uso de recursos (por ejemplo, uso de CPU) y garantiza una cantidad mínima y máxima de instancias activas.

---

## 3. Verificación y pruebas

Al finalizar la infraestructura, se accedió al dominio o al DNS proporcionado por el ALB para validar que la aplicación funcionaba correctamente. Se comprobó también que:

- El balanceador de carga redirige correctamente las peticiones a distintas instancias.
- El sistema de archivos EFS mantiene persistencia de datos compartidos.
- La base de datos RDS se conecta correctamente y almacena los datos esperados.
- El autoescalado crea o elimina instancias automáticamente según la carga.



