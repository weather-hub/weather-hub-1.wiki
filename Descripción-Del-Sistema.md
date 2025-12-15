## 1. Introducción

Weather-Hub es una plataforma web de código abierto diseñada para centralizar, gestionar y facilitar el acceso a datasets meteorológicos estructurados. El sistema está orientado tanto a usuarios finales interesados en la consulta de datos como a desarrolladores e investigadores que requieren una base sólida para el análisis, la reutilización y la extensión de conjuntos de datos climáticos.

La plataforma surge como una evolución de un proyecto previo, transformándose en un *hub* genérico de datasets meteorológicos. Esta conversión ha permitido ampliar el alcance funcional del sistema, dotándolo de capacidades avanzadas de búsqueda, control de acceso, versionado y colaboración. Weather-Hub promueve principios de ciencia abierta y reutilización de datos, proporcionando un entorno organizado, trazable y escalable.

Asimismo, el sistema cuenta con entornos de despliegue diferenciados para producción y desarrollo, lo que facilita la validación de nuevas funcionalidades antes de su publicación definitiva.

---

## 2. Objetivos del Sistema

Los objetivos principales de Weather-Hub son los siguientes:

1. **Centralización de datasets meteorológicos**  
   Proporcionar un repositorio único donde almacenar y consultar datasets relacionados con información climática y meteorológica.

2. **Gestión estructurada de metadatos**  
   Permitir que cada dataset esté acompañado de información descriptiva rica (autor, fecha, etiquetas, versión, tipo, etc.) que facilite su comprensión y reutilización.

3. **Acceso controlado mediante roles**  
   Implementar un sistema de usuarios y roles que permita definir permisos diferenciados según el perfil del usuario.

4. **Búsqueda eficiente y avanzada**  
   Facilitar la localización de datasets mediante filtros combinables y búsquedas por múltiples criterios.

5. **Escalabilidad y extensibilidad**  
   Diseñar una arquitectura modular que permita añadir nuevas funcionalidades, tipos de dataset o integraciones futuras.

6. **Calidad y mantenimiento continuo**  
   Asegurar la estabilidad del sistema mediante políticas de integración continua y buenas prácticas de desarrollo.

---

## 3. Arquitectura del Sistema

Weather-Hub sigue una arquitectura modular basada en una separación clara entre frontend, backend y persistencia de datos. Esta separación permite mantener el sistema escalable y fácil de mantener.

### 3.1 Backend

El backend constituye el núcleo funcional del sistema y es responsable de la lógica de negocio, la gestión de usuarios y el acceso a datos. Sus principales responsabilidades incluyen:

- **Gestión de datasets**: creación, modificación, consulta y eliminación de datasets y sus metadatos.
- **Control de acceso**: validación de permisos según el rol del usuario.
- **Búsqueda avanzada**: procesamiento de consultas complejas combinando múltiples filtros.
- **Gestión de versiones**: mantenimiento de diferentes versiones de un mismo dataset.

El backend expone una API que es consumida por el frontend y está diseñada para ser extensible a otros clientes o servicios en el futuro.

### 3.2 Frontend

El frontend proporciona la interfaz gráfica del sistema y está orientado a facilitar una experiencia de usuario clara e intuitiva. Entre sus principales funcionalidades se encuentran:

- Visualización del catálogo de datasets.
- Acceso a páginas de detalle con información completa de cada dataset.
- Formularios para creación y edición de datasets (según permisos).
- Interfaces administrativas para la gestión de usuarios y roles.
- Navegación y filtrado avanzado de datasets.

El diseño del frontend está alineado con los flujos funcionales del backend y se valida continuamente para asegurar la coherencia del sistema.

### 3.3 Base de Datos

Weather-Hub utiliza una base de datos relacional (MariaDB) como sistema de persistencia. En ella se almacenan:

- Información de datasets y sus metadatos.
- Versiones asociadas a cada dataset.
- Usuarios, roles y permisos.
- Relaciones entre datasets, etiquetas y autores.

El modelo de datos está normalizado para evitar redundancias y facilitar consultas eficientes, especialmente en operaciones de búsqueda avanzada.

### 3.4 Integración Continua y Despliegue

El proyecto incorpora políticas de integración continua (CI) que permiten verificar automáticamente la calidad del código antes de su integración en ramas principales. Estas políticas ayudan a detectar errores tempranamente y a mantener un estado estable del sistema en los entornos de despliegue.

---

## 4. Funcionalidades Principales

### 4.1 Gestión de Datasets

La gestión de datasets es la funcionalidad central de Weather-Hub. Cada dataset se define como una entidad con metadatos asociados, tales como:

- Título y descripción.
- Autor o responsables.
- Fecha de creación y publicación.
- Etiquetas o palabras clave.
- Tipo de dataset.

El sistema permite añadir nuevos datasets y mantenerlos organizados de forma coherente, facilitando su posterior localización y reutilización.

---

### 4.2 Versionado de Datasets

Una de las mejoras más relevantes del sistema es la incorporación del **versionado de datasets**. Esta funcionalidad permite:

- Publicar nuevas versiones de un dataset sin perder versiones anteriores.
- Mantener un historial claro de cambios.
- Garantizar la trazabilidad de los datos utilizados en análisis o investigaciones.

Cada versión se almacena como una entidad diferenciada, vinculada al dataset original, con su propia información temporal y descriptiva. Esto resulta especialmente útil en contextos científicos, donde la reproducibilidad es un requisito clave.

---

### 4.3 Búsqueda Avanzada de Datasets

Weather-Hub incorpora un mecanismo de **búsqueda avanzada de datasets** diseñado para facilitar la localización eficiente de información dentro de catálogos extensos. Este sistema permite a los usuarios combinar distintos criterios de filtrado, proporcionando resultados precisos y adaptados a sus necesidades.

Los criterios de búsqueda disponibles incluyen:

- **Búsqueda por texto libre**, que permite localizar datasets a partir de coincidencias en el título, la descripción, los autores o su afiliación.
- **Tipo o categoría de publicación**, con el fin de restringir los resultados a un ámbito concreto.
- **Etiquetas asociadas**, que facilitan la clasificación semántica y la recuperación temática de los datasets.
- **Rangos de fechas**, utilizados para filtrar los datasets según su fecha de creación.
- **Opciones de ordenación**, que permiten presentar los resultados priorizando los datasets más recientes o los más antiguos, según la preferencia del usuario.

Gracias a esta funcionalidad, el sistema mejora notablemente su usabilidad y capacidad de exploración, permitiendo un acceso ágil y preciso a la información incluso cuando el volumen de datos es elevado.


---

### 4.4 Roles y Permisos de Usuario

El sistema incluye un mecanismo de control de acceso basado en roles. Entre los roles contemplados se encuentran:

- **Administrador**: puede gestionar usuarios, asignar roles y configurar aspectos globales del sistema.
- **Usuario registrado**: puede consultar datasets y, dependiendo de la configuración, crear o modificar contenido.
- **Invitado**: acceso limitado a la consulta pública de datasets.

La asignación de roles permite proteger funcionalidades críticas y asegurar que solo usuarios autorizados puedan realizar acciones sensibles, como la administración del sistema o la modificación de datos existentes.

---

### 4.5 Comentarios en Datasets

Weather-Hub incorpora la funcionalidad de **comentarios sobre datasets**, lo que permite a los usuarios:

- Realizar observaciones sobre la calidad o el contenido de un dataset.
- Facilitar la colaboración y el intercambio de conocimiento.
- Proporcionar feedback a los autores de los datos.

Cada comentario, para que sea visible por todos los usuarios, deberá ser aceptado por el autor del dataset, también podra ser rechazado.
Esta característica refuerza el enfoque colaborativo de la plataforma y fomenta la mejora continua de los datasets publicados.

---

### 4.6 Seguridad y Control de Acceso

Para mejorar la seguridad del sistema, se han incorporado mecanismos adicionales como:

- **Límites de intentos de inicio de sesión**, con el objetivo de reducir riesgos asociados a ataques de fuerza bruta.
- Validación de permisos en todas las operaciones críticas del backend.
- Separación clara entre funcionalidades públicas y privadas.
- Doble factor de autenticación.

Estas medidas contribuyen a proteger tanto los datos almacenados como las cuentas de los usuarios.

---

## 5. Relación con Otros Sub-Sistemas

Weather-Hub se integra con diversos componentes y servicios externos que complementan su funcionamiento:

### 5.1 Entornos de Despliegue

El sistema se despliega en entornos diferenciados de desarrollo y producción, lo que permite probar nuevas funcionalidades antes de su liberación definitiva. Esta separación reduce riesgos y mejora la estabilidad del sistema en producción.

### 5.2 Herramientas de Desarrollo

El proyecto utiliza herramientas de control de versiones, automatización y validación que facilitan el trabajo colaborativo del equipo y garantizan la calidad del código a lo largo del tiempo.

---

## 6. Cambios Principales Realizados

A continuación se describen los cambios principales que se han llevado a cabo o planificado en el sistema, excluyendo explícitamente las tareas relacionadas únicamente con pruebas:

1. **Conversión del proyecto a Weather-Hub**  
   Reestructuración inicial del sistema para convertirlo en un hub genérico de datasets meteorológicos, ampliando su alcance y flexibilidad.

2. **Búsqueda avanzada de datasets**  
   Implementación de un módulo de búsqueda que permite combinar múltiples filtros para localizar datasets de forma eficiente.

3. **Visualización de versiones de datasets**  
   Planificación e integración del versionado, permitiendo consultar distintas versiones de un mismo dataset.

4. **Asignación de roles de administrador**  
   Desarrollo de la funcionalidad para asignar y gestionar roles de usuario, reforzando el control de acceso y la seguridad.

5. **Políticas de Integración Continua (CI)**  
   Incorporación de políticas de CI para asegurar la calidad del código y la estabilidad del sistema.

6. **Límite de inicio de sesión**  
   Introducción de restricciones en los intentos de login para mejorar la seguridad del sistema.

7. **Comentarios en datasets**  
   Habilitación de comentarios para fomentar la colaboración y el feedback entre usuarios.

---

## 7. Conclusiones

Weather-Hub es un sistema robusto, extensible y orientado a la gestión eficiente de datasets meteorológicos. Su arquitectura modular, junto con funcionalidades avanzadas como el versionado, la búsqueda avanzada y el control de acceso por roles, lo convierten en una plataforma adecuada para entornos académicos, científicos y técnicos.

Los cambios realizados reflejan una evolución clara hacia un sistema más completo, seguro y colaborativo, preparado para crecer y adaptarse a nuevas necesidades. Weather-Hub sienta así las bases para convertirse en un punto de referencia en la gestión y distribución de datos meteorológicos.

