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

Sus principales objetivos son:

➤ Facilitar la práctica de conocimientos sobre servicios de nube.
➤ Permitir evaluaciones interactivas.
➤ Proporcionar retroalimentación sobre los resultados.
➤ Reducir las barreras de acceso a herramientas de preparación.
➤ Incorporar progresivamente nuevas certificaciones.

3. Arquitectura tecnológica

El proyecto utiliza una arquitectura serverless basada en alojamiento web estático, sin necesidad de administrar servidores tradicionales.

Componentes principales:

Tecnología	                    Función
HTML5	                  Estructura de la aplicación
CSS3	                  Diseño e interfaz visual
JavaScript	            Lógica interactiva del simulador
GitHub	                Repositorio y control de versiones
GitHub Actions	        Integración y despliegue continuos
OpenID Connect (OIDC)	  Autenticación federada
AWS IAM	                Administración de roles y permisos
Amazon S3	              Almacenamiento y alojamiento web

Funcionamiento de la arquitectura

Flujo de desarrollo y publicación:
➤ El desarrollador actualiza el código fuente en GitHub.
➤ Los cambios se registran mediante un commit en la rama main.
➤ GitHub Actions detecta automáticamente la actualización.
➤ El workflow solicita autenticación temporal mediante OIDC.
➤ AWS IAM valida la identidad y autoriza el uso del rol configurado.
➤ GitHub Actions publica el archivo index.html en Amazon S3.
➤ Amazon S3 proporciona acceso público al simulador.

Flujo de los usuarios:
➤ El usuario ingresa a la dirección pública del simulador.
➤ Amazon S3 entrega el archivo HTML.
➤ El navegador ejecuta el código JavaScript.
➤ El usuario interactúa con los cuestionarios.
➤ Los resultados se calculan en el navegador.

Esta arquitectura permite ejecutar el simulador sin un servidor de aplicaciones dedicado.

4. Seguridad

La solución incorpora diferentes mecanismos de seguridad.

➤ Autenticación entre GitHub y AWS
Se implementó OpenID Connect (OIDC) para permitir que GitHub Actions se autentique en AWS mediante credenciales temporales.
Esto evita almacenar claves permanentes de acceso a AWS dentro del repositorio.

➤ Control de permisos
El rol IAM utilizado para el despliegue tiene permisos limitados:
s3:ListBucket: consultar objetos del bucket.
s3:PutObject: publicar y actualizar archivos.

La política está restringida al bucket:
exam-simulator-practica

➤ Acceso público
El sitio utiliza una política de lectura pública mediante s3:GetObject.
Los visitantes pueden consultar el contenido, pero esta política no les concede permisos para modificar o eliminar archivos.
Limitación actual: El endpoint de alojamiento web de S3 utiliza HTTP. Se contempla incorporar HTTPS mediante Amazon CloudFront en una etapa posterior.

5. Automatización CI/CD
Uno de los principales componentes técnicos del proyecto es la automatización de publicaciones.

Se implementó un workflow denominado:
deploy-s3.yml

Ubicado en:
.github/workflows/

Beneficios de la automatización
➤ Eliminación de cargas manuales de archivos.
➤ Reducción de errores operativos.
➤ Control de versiones del código fuente.
➤ Publicaciones repetibles.
➤ Integración segura entre GitHub y AWS.
➤ Facilidad para incorporar futuras mejoras.

El proceso se ejecuta automáticamente cuando se registran cambios en la rama main y también permite ejecuciones manuales.
Actualmente, el despliegue publica el archivo index.html.

6. Optimización de costos

La arquitectura fue diseñada considerando los beneficios gratuitos disponibles en AWS y GitHub.

Estrategia de optimización

➤ Uso de Amazon S3 en lugar de servidores EC2.
➤ Ejecución de la lógica del simulador en el navegador.
➤ Ausencia de una base de datos administrada.
➤ Automatización mediante GitHub Actions.
➤ Uso de autenticación OIDC sin credenciales permanentes.
➤ Administración de permisos mediante AWS IAM.

Consideración: El uso de S3 puede generar cargos por almacenamiento, solicitudes y transferencia de datos. La arquitectura busca minimizar costos, pero no garantiza un gasto de US$0.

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
