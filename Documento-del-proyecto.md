Aquí tienes el archivo `Documento-del-proyecto.md` reorganizado.

Este archivo actúa ahora como el **documento maestro (índice)**. Contiene directamente los apartados obligatorios que pediste mantener (Indicadores, Integración, Conclusiones) y enlaza a los archivos externos que hemos ido generando para el resto de secciones, coincidiendo exactamente con la estructura de archivos que mostraste en la imagen (`.wiki`).

-----

# Weather Hub - Documento del Proyecto

| **Proyecto**        | **Weather Hub**                            |
| :------------------ | :----------------------------------------- |
| **Curso Académico** | 2024-2025                                  |
| **Grupo**           | [INDICAR GRUPO: 1, 2 o 3] ([MAÑANA/TARDE]) |
| **Repositorio**     | [Enlace al repositorio]                    |

## Miembros del Equipo

  * **[Apellidos, Nombre]** - [Email institucional]
  * **[Apellidos, Nombre]** - [Email institucional]
  * **[Apellidos, Nombre]** - [Email institucional]
  * **[Apellidos, Nombre]** - [Email institucional]
  * **[Apellidos, Nombre]** - [Email institucional]
  * **[Apellidos, Nombre]** - [Email institucional]

-----

# 1\. Resumen Ejecutivo

Para consultar la síntesis del trabajo realizado y los datos fundamentales del proyecto, por favor acceda al siguiente documento:

👉 **[Ir al Resumen Ejecutivo](./Resumen_Ejecutivo.md)**

-----

# 2\. Descripción del Sistema

Para consultar la explicación funcional y arquitectónica del sistema, así como los componentes técnicos y su relación con otros subsistemas, acceda al siguiente documento:

👉 **[Ir a la Descripción del Sistema](./Descripci%C3%B3n_Del_Sistema.md)**

-----

# 3\. Visión Global del Proceso de Desarrollo

Para consultar la metodología, el ciclo de vida, las herramientas de gestión de la configuración utilizadas y la política de ramas, acceda al siguiente documento:

👉 **[Ir a Visión Global](./Vision_Global.md)**

Este apartado incluye a su vez los detalles específicos sobre:

### 3.1. Entorno de Desarrollo

Manual de instalación, versiones y scripts de automatización:
👉 **[Ir al Entorno de Desarrollo](./Entorno_De_Desarrollo.md)**

### 3.2. Ejercicio de Propuesta de Cambio

Ejemplo práctico paso a paso del ciclo de vida de una tarea:
👉 **[Ir al Ejercicio de Propuesta de Cambio](./Ejercicio_Propuesta_De_Cambio.md)**

-----

# 4\. Indicadores del Proyecto

A continuación, se presentan las métricas de esfuerzo y resultados del equipo.
*(Enlace a las evidencias en el repositorio: [Issues](https://www.google.com/search?q=enlace), [Commits](https://www.google.com/search?q=enlace), [Graphs](https://www.google.com/search?q=enlace))*

| Miembro del equipo      | Horas   | Commits | LoC     | Test    | Issues  | Work Item           | Dificultad         |
| :---------------------- | :------ | :------ | :------ | :------ | :------ | :------------------ | :----------------- |
| **[Apellidos, Nombre]** | HH      | XX      | YY      | ZZ      | II      | [Descripción breve] | H/M/L              |
| **[Apellidos, Nombre]** | HH      | XX      | YY      | ZZ      | II      | [Descripción breve] | H/M/L              |
| **[Apellidos, Nombre]** | HH      | XX      | YY      | ZZ      | II      | [Descripción breve] | H/M/L              |
| **[Apellidos, Nombre]** | HH      | XX      | YY      | ZZ      | II      | [Descripción breve] | H/M/L              |
| **TOTAL**               | **tHH** | **tXX** | **tYY** | **tZZ** | **tII** | -                   | **H(X)/M(Y)/L(Z)** |

**Leyenda:**

  * **Horas:** Número de horas empleadas en el proyecto.
  * **Commits:** Solo commits hechos por miembros del equipo (excluye previos).
  * **LoC:** Líneas de código producidas por el equipo.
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