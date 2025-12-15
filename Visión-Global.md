
# 5\. Visión Global del Proceso de Desarrollo

Este apartado detalla la metodología, el ciclo de vida del software y las herramientas de gestión de la configuración utilizadas durante la construcción de **Weather Hub**. El proceso se ha diseñado bajo los principios de **Integración Continua (CI)** y **Despliegue Continuo (CD)**, priorizando la validación automática y una política de ramas estricta gestionada mediante fusiones locales (*local merges*).

## 5.1. Metodología y Gestión del Trabajo

El desarrollo se centraliza en GitHub, donde se gestiona la trazabilidad completa desde la definición del requisito hasta su puesta en producción.

### 5.1.1. Taxonomía de Tareas (GitHub Issues)

Ningún cambio se realiza en el código sin una **Issue** asociada. Utilizamos las Templates configuradas en el repositorio para categorizar el trabajo:

  * **Planned Work Template:** Para crear issues de trabajo planificado.
  * **Unplanned Work Template:** Para nuevas issues de trabajo no planificado.
  * **Test Work Item:** Para crear issues de trabajo de testing.

Para la organización, aplicamos una taxonomía estricta de **Labels** (Etiquetas) y Tipos:

  * **Tipos:** `Bug`, `Feature`, `Task` (mantenimiento).
  * **Etiquetas clave:** `documentation`, `fix`, `hard`/`medium`/`low` (dificultad/prioridad), `incidence`, `test`, `planned`/`unplanned`.

### 5.1.2. Flujo de Estados

El progreso se visualiza en el **GitHub Project Board** con los siguientes estados:

1.  **Todo:** Tarea creada y pendiente.
2.  **In Progress:** Desarrollo activo (rama creada).
3.  **Done:** Tarea completada, mergeada en `trunk` y desplegada.

## 5.2. Herramientas y Entorno Tecnológico

Hemos orquestado un ecosistema de herramientas que automatizan la calidad del código. Destaca el uso de scripts propios para la configuración del entorno.

| Herramienta                 | Función en el Proyecto                                                                                     |
| :-------------------------- | :--------------------------------------------------------------------------------------------------------- |
| **Git & GitHub**            | Repositorio central y gestión de issues.                                                                   |
| **Script de Configuración** | Script `setup_hooks.sh` que instala y configura automáticamente los hooks de git.                     |
| **Pre-commit Hooks**        | Ejecución local de linters y formateadores antes de cada commit. Validación de mensajes de commit. Ejecución de tests                                           |
| **GitHub Actions**          | CI en la nube. Ejecución de workflows específicos: `Advanced Docker Build Workflow`, `Commits Syntax Checker`, `Python Lint`,`Pytest`, `Notificación de Push al Equipo`, `Release Automática`, `Despliegue en Render`  . |
| **Render**                  | Despliegue automático tras la detección de tags de versión.                                                |

> Para detalles sobre cómo ejecutar el script de configuración y preparar el entorno, consulte:
> 👉 **[6. Entorno de Desarrollo e Instalación](https://github.com/weather-hub/weather-hub-1/wiki/Entorno-De-Desarrollo)**

## 5.3. Estrategia de Ramas y Ciclo de Vida del Código

El equipo utiliza una política de ramas basada en `trunk` con ramas de corta duración y fusiones locales. **No se utilizan Pull Requests** para la integración, sino que se valida la rama de feature remotamente antes de realizar el merge localmente.

### 5.3.1. Política de Branching

  * **Rama Principal:** `trunk`.
  * **Ramas de Trabajo:** Deben crearse siempre desde `trunk` y seguir la nomenclatura estricta (fallaría cualquier intento de mergear a la rama trunk si no se siguieran esos nombres debido a la protección de ramas):
      * `feature/nombre-descriptivo-tarea`
      * `task/nombre-descriptivo-tarea`


### 5.3.2. Flujo de Trabajo Detallado (Workflow)

1.  **Inicio:** Se asigna la Issue y se mueve a "In Progress". Se crea la rama localmente.
2.  **Desarrollo y Pre-commit:**
      * Se trabaja en local.
      * Gracias al script de configuración, antes de cada commit se ejecutan los **hooks de pre-commit** (`pre-commit run --all-files`). Esto asegura que no se commitea código mal formateado.
      * Se usan **Conventional Commits** (`feat:`, `fix:`).
3.  **Validación Remota:**
      * Se hace push de la rama (`feature/...`) al repositorio remoto.
      * Esto dispara automáticamente los **GitHub Actions** definidos: `Advanced Docker Build Workflow`, `Commits Syntax Checker`, `Python Lint`,`Pytest`.
      * **Regla de Oro:** Solo si los Actions pasan en verde en la rama remota, se procede al siguiente paso. Existe una validación de ramas que prohibe merges a la rama Trunk si no pasan los checks.
4.  **Merge Local:**
      * El desarrollador vuelve a la rama `trunk` en su máquina.
      * Realiza el merge de la rama de desarrollo: `git merge feature/...`.
5.  **Integración y Despliegue:**
      * Se hace push de `trunk` actualizado.
      * Esto dispara nuevamente los Actions de CI. Al pasar, se genera automáticamente un **Tag** de versión.
      * **Render** detecta el nuevo Tag y despliega a preproducción.
6.  **Cierre:** Se borra la rama y se cierra la Issue.

## 5.4. Ejemplo de Ciclo de Vida: Propuesta de Cambio

Para ilustrar este proceso, proponemos un cambio mínimo pero que recorre todo el ciclo.

**Escenario:** Se detecta un error tipográfico en el título de la página principal ("Bienvenido a Wheater Hub" en lugar de "Weather Hub").

### Abordaje del ciclo completo:

1.  **Gestión:** Se crea una Issue tipo `Bug` con label `fix` y `low`. Se mueve a **In Progress**.
2.  **Rama:** Se crea la rama `task/correcion-titulo-home`.
3.  **Cambio y Validación Local:**
      * Se corrige el texto en el archivo `base_template.html`.
      * Al intentar hacer commit, el sistema de **pre-commit** configurado verifica que no haya errores de sintaxis.
      * Commit: `fix: corregir typo en título principal`.
4.  **Validación CI:**
      * `git push origin task/correcion-titulo-home`.
      * Los GitHub Actions ejecutan los tests automatizados para asegurar que el cambio de texto no rompe la compilación.
5.  **Puesta en Preproducción:**
      * Al verificar que los Actions están en verde, se hace merge a `trunk` localmente y se sube (`git push origin trunk`).
      * El sistema crea el tag (ej. `v1.0.1`)
      * Render despliega la nueva versión con un github actiosn. Para preproducción si es en la rama trunk, y para producción si es main.

> El paso a paso técnico de este ejemplo, incluyendo los comandos de consola exactos para el merge y la verificación de los actions, se detalla en:
>
> 🚀 **[7. Ejercicio de Propuesta de Cambio](https://github.com/weather-hub/weather-hub-1/wiki/Ejercicio-De-Propuesta-De-Cambio)**

## Paso a Producción:

Para pasar el código de Trunk (preproducción) a Main (producción), se tienen definidas unas condiciones específicas:

1. Un bug.
2. Una funcionalidad completamente testeada.

Al darse estas condiciones, simplemente se mergea trunk a main. Y se desencadenan los mismos workflows y si todo va bien, se envía a render para el despliegue automáticamente.

## 5.5. Conclusiones del Proceso

Esta metodología de **validación remota previa al merge local** permite agilidad sin sacrificar calidad. El uso de scripts de pre-configuración asegura que todos los desarrolladores, independientemente de su entorno, cumplan con los mismos estándares de código antes incluso de subir sus cambios. Y mantiene la calidad metodológica y de código debido a que hace imposible mergear sin pasar test, sin buenos mensajes de commit, y sin haber formateado el código.