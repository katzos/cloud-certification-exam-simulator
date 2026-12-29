# Cloud Certification Exam Simulator

Aplicación web estática e interactiva para practicar exámenes de certificación en la nube (actualmente enfocada en AWS: Cloud Practitioner CLF-C02 y AI Practitioner AIF-C01, con soporte bilingüe en español e inglés).

➤ **Demo en vivo:** https://exam-simulator-practica.s3.us-east-1.amazonaws.com/index.html

➤ **Arquitectura de la solución:**

![Arquitectura de la solución](docs/architecture.png)

**¿Qué contiene el proyecto?**

* **Interfaz y lógica web (`index.html`):** Aplicación desarrollada con HTML5, CSS3 y JavaScript puro que ejecuta simuladores cronometrados (con modo práctica e historial) directamente en el navegador, sin necesidad de servidores ni bases de datos.
* **Pipeline de despliegue (`.github/workflows/deploy-s3.yml`):** Flujo automatizado en GitHub Actions que conecta el repositorio con AWS.

**Problema que resuelve**

Mantener y actualizar un sitio web estático de forma manual implica entrar constantemente a la consola de la nube para subir archivos, lo que consume tiempo y aumenta el riesgo de errores operativos. Además, conectar herramientas externas a AWS suele requerir almacenar llaves de acceso estáticas, creando riesgos de seguridad.

**Solución e integración GitHub + AWS**

Para resolver el mantenimiento del sitio de forma segura y automática, se implementó una arquitectura serverless con despliegue continuo:
1. **Alojamiento en Amazon S3:** El sitio se hospeda como web estática en un bucket de S3 con acceso de solo lectura pública, eliminando costos y mantenimiento de servidores tradicionales.
2. **Despliegue automático por commit:** Cada vez que se realiza un push o commit hacia la rama main con cambios en index.html, GitHub Actions inicia automáticamente el proceso de actualización.
3. **Conexión segura sin contraseñas (OIDC):** Se integró OpenID Connect (OIDC) entre GitHub y AWS IAM. Esto permite que GitHub solicite credenciales temporales a AWS en cada ejecución para subir los cambios al bucket, evitando guardar llaves o secretos permanentes en el repositorio.

**Herramientas - Tecnológico**

* **Frontend:** HTML5, CSS3, JavaScript.
* **Cloud & Alojamiento:** Amazon S3, AWS IAM, AWS STS.
* **CI/CD & Seguridad:** GitHub, GitHub Actions, OpenID Connect (OIDC). S3 como plataforma de alojamiento y GitHub Actions para automatizar las actualizaciones.

El proyecto busca evolucionar hacia una plataforma de preparación para múltiples certificaciones, manteniendo como prioridades la accesibilidad, la facilidad de mantenimiento y la optimización de costos.
