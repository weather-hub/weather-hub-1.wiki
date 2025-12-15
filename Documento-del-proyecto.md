# 1\. Resumen Ejecutivo

Para consultar la síntesis del trabajo realizado y los datos fundamentales del proyecto, por favor acceda al siguiente documento:

👉 **[Ir al Resumen Ejecutivo](https://github.com/weather-hub/weather-hub-1/wiki/Resumen-Ejecutivo)**

-----

# 2\. Descripción del Sistema

Para consultar la explicación funcional y arquitectónica del sistema, así como los componentes técnicos y su relación con otros subsistemas, acceda al siguiente documento:

👉 **[Ir a la Descripción del Sistema](https://github.com/weather-hub/weather-hub-1/wiki/Descripci%C3%B3n-Del-Sistema)**

-----

# 3\. Visión Global del Proceso de Desarrollo

Para consultar la metodología, el ciclo de vida, las herramientas de gestión de la configuración utilizadas y la política de ramas, acceda al siguiente documento:

👉 **[Ir a Visión Global](https://github.com/weather-hub/weather-hub-1/wiki/Visi%C3%B3n-Global)**

Este apartado incluye a su vez los detalles específicos sobre:

### 3.1. Entorno de Desarrollo

Manual de instalación, versiones y scripts de automatización:
👉 **[Ir al Entorno de Desarrollo](https://github.com/weather-hub/weather-hub-1/wiki/Entorno-De-Desarrollo)**

### 3.2. Ejercicio de Propuesta de Cambio

Ejemplo práctico paso a paso del ciclo de vida de una tarea:
👉 **[Ir al Ejercicio de Propuesta de Cambio](https://github.com/weather-hub/weather-hub-1/wiki/Ejercicio-De-Propuesta-De-Cambio)**

-----

# 4\. Indicadores del Proyecto

A continuación, se presentan las métricas de esfuerzo y resultados del equipo.
*(Enlace a las evidencias en el repositorio: [Issues](https://github.com/weather-hub/weather-hub-1/issues?q=is%3Aissue%20state%3Aclosed), [Commits](https://github.com/weather-hub/weather-hub-1/commits/main/), [Graphs](https://github.com/weather-hub/weather-hub-1/pulse))*

| Miembro del equipo      | Horas   | Commits | LoC     | Test    | Issues  | Work Item           | Dificultad         |
| :---------------------- | :------ | :------ | :------ | :------ | :------ | :------------------ | :----------------- |
| **Cardesa, Juan** | 50     |    18   | 807      | 18      | #34, #29, #25, #28, #58, #30, #12, #4       | #77 (admin roles)  |  M              |
| **Gómez, Oscar** | 50      | 20      | 5972      | 42      |    #49, #46, #47, #50, #51   | #89 (Two-factor authentication) | H              |
| **Castilla, Alejandro** | 50      | 28      | 1004      | 27      | #6, #15, #14, #17, #20, #31, #33, #38, #39, #40, #45, #48      | #83 (advanced search) | M             |
| **Regidor, Miguel** | 50      | 28      | 2094      | 35      |   #37, #36, #43, #42, #24, #32, #23, #11    | #86 (Viewing versions of a dataset) | H            |
| **Mir, Miguel** | 50      | 51      | 851    |   8    |   #19, #59, #56, #57, #61, #54, #52, #55, #18, #2, #1    | #104 (WI-newdataset) | H             |
| **Martinez, Ignacio** | 50      | 17      | 824    | 13      | #53, #35, #9, #10, #26, #27     | #101 (comments on datasets), #90 (rate limiting on login) | L, L            |
| **TOTAL**               | **250** | **162** | **11,552** | **143** | **52** | **7**                   | **H(3)/M(2)/L(2)** |

**Leyenda:**

  * **Horas:** Número de horas empleadas en el proyecto.
  * **Commits:** Solo commits hechos por miembros del equipo (excluye previos).
  * **LoC:** Líneas de código PYTHON producidas por el equipo.
  * **Test:** Tests nuevos realizados por el equipo.
  * **Issues:** Issues gestionadas por el equipo.
  * **Work Item:** Principal WI del que se ha hecho cargo el miembro.
  * **Dificultad:** H (High), M (Medium), L (Low).

-----

# 5\. Integración con otros equipos

Durante el desarrollo del proyecto se ha llevado a cabo una integración activa con otros equipos de trabajo, con el objetivo de fomentar la coherencia funcional del sistema, la reutilización de trabajo y la alineación en criterios de calidad, especialmente en lo relativo a Working Items (WI) y pruebas asociadas.

## [Weather-Hub-2](https://github.com/weather-hub/weather-hub-2)

### Descripción de la integración

El equipo **weather-hub-1** (nuestro equipo) ha mantenido una integración directa y continua con el equipo **weather-hub-2**. Esta integración se ha basado en el intercambio y compartición de Working Items (WI) entre ambos equipos.

Ambos grupos han trabajado sobre un conjunto común de WI, lo que ha implicado que:

  - Los requisitos funcionales definidos en los WI fueran compartidos y entendidos de forma homogénea por ambos equipos.
  - Los criterios de aceptación y los escenarios de uso estuvieran alineados.
  - Los tests asociados a dichos WI fueran también compartidos, reutilizados o adaptados entre ambos repositorios, garantizando así un nivel de calidad consistente en las distintas implementaciones.

### Motivo de la integración

El principal motivo de esta integración ha sido **ampliar las funcionalidades de Weather Hub** mediante una colaboración estrecha entre equipos, asegurando a su vez la coherencia funcional y de calidad entre las distintas partes del sistema desarrolladas por equipos diferentes, evitando duplicidades, divergencias en los requisitos y discrepancias en el comportamiento esperado.

### Lugar en el que se ha dado la integración

La integración se ha materializado principalmente en:

  - La definición y seguimiento de los **Working Items compartidos**.
  - El uso coordinado de los **repositorios Git** y sus respectivas **issues**.
  - La alineación en los **tests automatizados**, de manera que un WI validado por un equipo pudiera ser considerado válido también para el otro.

Esta forma de trabajo ha permitido una **colaboración efectiva entre equipos**, favoreciendo una visión global del sistema y facilitando la integración futura de componentes en un entorno común de producción.

-----

# 6\. Conclusiones y Trabajo Futuro

La realización del proyecto **Weather Hub** ha supuesto la aplicación práctica de los conceptos fundamentales de la Gestión de la Configuración del Software y la Evolución de Sistemas. Más allá de la implementación de nuevas funcionalidades, el valor central de este entregable reside en la **arquitectura de procesos** que se ha construido para soportar el ciclo de vida del desarrollo.

## 6.1. Conclusiones

A modo de resumen, se destacan las siguientes conclusiones principales:

1.  **Robustez del Flujo de Trabajo (Workflow):** Se ha demostrado que una política de ramas estricta, combinada con una validación remota previa a la integración (CI), elimina prácticamente la posibilidad de introducir código defectuoso en la rama principal (`trunk`). La decisión de utilizar **merges locales** validados ha reforzado la comprensión del funcionamiento interno de Git.
2.  **Automatización como Estandarte:** La implementación de scripts de configuración del entorno (Setup Script), junto con el uso de **pre-commit hooks** y **GitHub Actions**, ha homogeneizado la forma de trabajar, eliminando el problema de "funciona en mi máquina".
3.  **Integración y Despliegue Continuo (CI/CD):** La conexión automatizada entre el versionado en GitHub y el despliegue en **Render** ha permitido una agilidad notable, liberando nuevas versiones en cuestión de minutos.
4.  **Colaboración Inter-equipos:** La integración coordinada con el equipo *Weather-Hub-2* ha validado la capacidad del sistema para evolucionar en un entorno distribuido.

En definitiva, el sistema entregado no es solo un producto software funcional, sino un **ecosistema de desarrollo maduro**, escalable y documentado.

## 6.2. Trabajo Futuro

Se han identificado varias áreas de mejora para futuras iteraciones (curso siguiente):

  * **Code Review Formal:** Transición hacia un modelo basado estrictamente en Pull Requests (PRs) con aprobaciones obligatorias para añadir una capa de calidad semántica humana.
  * **Entornos de Pre-producción (Staging):** Configurar un entorno intermedio en Render para validación visual manual antes de la promoción automática a producción.
  * **Ampliación de Tests (E2E):** Incorporar pruebas End-to-End con herramientas como Selenium o Cypress para asegurar los flujos críticos de usuario.
  * **Monitorización:** Integrar herramientas como Sentry o Prometheus para obtener métricas de rendimiento y errores en tiempo real en producción.
  * **Contenerización en Producción:** Desplegar la imagen Docker directamente en producción para garantizar paridad absoluta con el entorno de desarrollo.