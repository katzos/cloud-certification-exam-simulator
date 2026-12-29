# Cloud Certification Exam Simulator
Plataforma interactiva de preparación para certificaciones en la nube

1. Descripción del proyecto

Cloud Certification Exam Simulator es una aplicación web interactiva diseñada para facilitar la preparación de certificaciones relacionadas con tecnologías de computación en la nube.

La plataforma permite a los usuarios practicar sus conocimientos mediante cuestionarios de evaluación, ofreciendo una alternativa accesible para reforzar conceptos técnicos antes de presentar un examen de certificación.

Actualmente, el proyecto está enfocado en Amazon Web Services (AWS), con planes de expansión hacia Microsoft Azure.
El simulador fue desarrollado utilizando HTML, CSS y JavaScript, y está alojado en Amazon S3 mediante una arquitectura web estática.

➤ Acceder al simulador: https://exam-simulator-practica.s3.us-east-1.amazonaws.com/index.html

➤ Arquitectura de la solución: ![Arquitectura Cloud Certification Exam Simulator](docs/architecture.png)

2. Problemática que resuelve

La preparación para certificaciones tecnológicas puede representar diferentes desafíos:

- **Accesibilidad:** Algunas plataformas de práctica requieren suscripciones o pagos.
- **Disponibilidad:** Los usuarios necesitan herramientas accesibles desde cualquier ubicación.
- **Práctica continua:** Es importante reforzar conocimientos mediante evaluaciones.
- **Diversidad de contenido:** Los estudiantes pueden necesitar practicar diferentes certificaciones.
- **Simplicidad:** No todos los usuarios requieren una plataforma compleja con registro y autenticación.

✅ Solución propuesta

El proyecto busca proporcionar una herramienta gratuita, accesible desde un navegador web y orientada al aprendizaje autónomo.

**Sus principales objetivos son:**

1. Facilitar la práctica de conocimientos sobre servicios de nube.
2. Permitir evaluaciones interactivas.
3. Proporcionar retroalimentación sobre los resultados.
4. Reducir las barreras de acceso a herramientas de preparación.
5. Incorporar progresivamente nuevas certificaciones.

3. Arquitectura tecnológica

El proyecto utiliza una arquitectura serverless basada en alojamiento web estático, sin necesidad de administrar servidores tradicionales.

| Tecnología | Función |
|---|---|
| HTML5 | Estructura de la aplicación |
| CSS3 | Diseño e interfaz visual |
| JavaScript | Lógica interactiva del simulador |
| GitHub | Repositorio y control de versiones |
| GitHub Actions | Integración y despliegue continuos (CI/CD) |
| OpenID Connect (OIDC) | Autenticación federada |
| AWS IAM | Administración de roles y permisos |
| Amazon S3 | Almacenamiento y alojamiento web |

Funcionamiento de la arquitectura

Flujo de desarrollo y publicación:
1. El desarrollador actualiza el código fuente en GitHub.
2. Los cambios se registran mediante un commit en la rama `main`.
3. GitHub Actions detecta automáticamente la actualización.
4. El workflow solicita autenticación temporal mediante OIDC.
5. AWS IAM valida la identidad y autoriza el uso del rol configurado.
6. GitHub Actions publica el archivo `index.html` en Amazon S3.
7. Amazon S3 proporciona acceso público al simulador.

Flujo de los usuarios:
1. El usuario ingresa a la dirección pública del simulador.
2. Amazon S3 entrega el archivo HTML.
3. El navegador ejecuta el código JavaScript.
4. El usuario interactúa con los cuestionarios.
5. Los resultados se calculan en el navegador.

**Esta arquitectura permite ejecutar el simulador sin un servidor de aplicaciones dedicado.**

4. Seguridad

La solución incorpora diferentes mecanismos de seguridad.

➤ Autenticación entre GitHub y AWS
Se implementó **OpenID Connect (OIDC)** para permitir que GitHub Actions se autentique en AWS mediante credenciales temporales.

**Beneficios:**
- Evita almacenar claves permanentes de AWS en GitHub.
- Permite utilizar autenticación federada.
- Reduce la exposición de credenciales.
- Restringe el acceso al repositorio y rama autorizados.

➤ Control de permisos
| Permiso | Función |
|---|---|
| `s3:ListBucket` | Consultar objetos del bucket |
| `s3:PutObject` | Publicar y actualizar archivos |

**Bucket autorizado:**
exam-simulator-practica

➤ Acceso público
El sitio utiliza una política de lectura pública mediante:

`s3:GetObject`

Esta configuración permite:

- Consultar el contenido del simulador.
- Acceder a los archivos públicos del sitio.
- Utilizar la aplicación desde un navegador web.

**Restricciones:**

- Los visitantes no reciben permisos para modificar archivos.
- Los visitantes no reciben permisos para eliminar objetos.
- Los visitantes no reciben permisos para cargar archivos.

### ⚠️ Limitación actual
El endpoint de alojamiento web de Amazon S3 utiliza HTTP.
Se contempla incorporar **HTTPS mediante Amazon CloudFront** en una etapa posterior.

5. Automatización CI/CD
Uno de los principales componentes técnicos del proyecto es la automatización de publicaciones mediante **GitHub Actions**.

Se implementó un workflow:
**Nombre del workflow:**
`deploy-s3.yml`

**Ubicación:**
`.github/workflows/deploy-s3.yml`

### 🚀 Beneficios de la automatización

- Eliminación de cargas manuales de archivos.
- Reducción de errores operativos.
- Control de versiones del código fuente.
- Publicaciones repetibles.
- Integración segura entre GitHub y AWS.
- Facilidad para incorporar futuras mejoras.
- Optimización del proceso de despliegue.

### ⚙️ Funcionamiento

1. Se registra un cambio en la rama `main`.
2. GitHub Actions inicia el workflow.
3. Se descarga el código fuente del repositorio.
4. Se establece una conexión segura con AWS mediante OIDC.
5. AWS IAM proporciona credenciales temporales.
6. El archivo actualizado se publica en Amazon S3.
7. El simulador queda disponible con la nueva versión.

**El workflow también permite ejecuciones manuales.**

Actualmente, el despliegue publica el archivo `index.html`.

6. Optimización de costos

La arquitectura fue diseñada considerando los beneficios gratuitos disponibles en **Amazon Web Services y GitHub**.

### 📉 Estrategia de optimización

- **Amazon S3:** Alojamiento web estático sin administrar servidores EC2.

- **JavaScript:** Ejecución de la lógica del simulador directamente en el navegador.

- **Sin base de datos:** No se requiere actualmente un servicio de almacenamiento de resultados.

- **GitHub Actions:** Automatización de publicaciones mediante workflows.

- **OpenID Connect:** Autenticación mediante credenciales temporales.

- **AWS IAM:** Administración de permisos sin servicios adicionales de autenticación para el despliegue.

### 📊 Recursos utilizados

| Servicio | Uso en el proyecto |
|---|---|
| Amazon S3 | Alojamiento del simulador |
| GitHub | Control de versiones |
| GitHub Actions | Automatización CI/CD |
| AWS IAM | Administración de permisos |
| AWS STS | Credenciales temporales |
| OIDC | Autenticación federada |

### ⚠️ Consideraciones de costos

La arquitectura busca mantener los costos operativos al mínimo.

Sin embargo, el uso de Amazon S3 puede generar cargos dependiendo de:

- Almacenamiento utilizado.
- Cantidad de solicitudes.
- Transferencia de datos.
- Beneficios gratuitos disponibles en la cuenta AWS.

**El objetivo es mantener una solución accesible, escalable y económicamente sostenible.**

7.Evolución del proyecto

| Fase | Funcionalidad | Estado |
|:---:|---|---|
| 1 | Desarrollo del simulador AWS | ✅ Implementado |
| 2 | Alojamiento web en Amazon S3 | ✅ Implementado |
| 3 | Repositorio público en GitHub | ✅ Implementado |
| 4 | Autenticación OIDC con AWS IAM | ✅ Implementado |
| 5 | Automatización CI/CD | ✅ Implementado |
| 6 | Separación de preguntas en JSON | 📋 Planeado |
| 7 | Implementación de HTTPS | 📋 Planeado |
| 8 | Estadísticas e historial de resultados | 💡 Propuesto |
| 9 | Evaluación de sostenibilidad económica | 💡 Futuro |


8. Competencias técnicas demostradas

Este proyecto permite demostrar experiencia práctica en:

### ☁️ Cloud Computing

- Amazon Web Services (AWS)
- Amazon S3
- AWS Identity and Access Management (IAM)
- Arquitecturas web estáticas
- Administración de infraestructura en la nube

### ⚙️ DevOps

- GitHub Actions
- Automatización CI/CD
- Control y gestión de versiones con GitHub
- Despliegues automatizados en Amazon S3
- Integración entre servicios de nube

### 🔐 Seguridad

- OpenID Connect (OIDC)
- Autenticación federada
- Políticas y roles de AWS IAM
- Principio de mínimo privilegio
- Credenciales temporales mediante AWS STS

### 💻 Desarrollo web

- HTML5
- CSS3
- JavaScript
- Desarrollo de aplicaciones web interactivas
- Alojamiento de sitios web estáticos

9.Conclusión

Cloud Certification Exam Simulator es un proyecto de desarrollo web y computación en la nube que combina una solución educativa con prácticas de automatización, seguridad y administración de infraestructura.

Su arquitectura permite publicar una aplicación interactiva sin administrar servidores, utilizando Amazon S3 como plataforma de alojamiento y GitHub Actions para automatizar las actualizaciones.

El proyecto busca evolucionar hacia una plataforma de preparación para múltiples certificaciones, manteniendo como prioridades la accesibilidad, la facilidad de mantenimiento y la optimización de costos.
