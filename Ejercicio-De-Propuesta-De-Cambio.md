

# 7\. Ejercicio de Propuesta de Cambio

Este apartado documenta un ciclo de desarrollo completo para ilustrar de forma práctica la política de gestión de la configuración y el flujo de trabajo del equipo **Weather Hub**.

El ejercicio consiste en la corrección de un error tipográfico menor en la página de inicio de la aplicación. A pesar de la simplicidad técnica del cambio, se seguirán **rigurosamente** todos los pasos de calidad, validación y despliegue definidos en el proyecto.

-----

## 7.1. Escenario del Cambio

  * **Problema detectado:** El título principal de la aplicación muestra el texto "Bienvenido a **Wheater** Hub" en lugar de "Bienvenido a **Weather** Hub".
  * **Tipo de cambio:** Corrección de bug (`fix`).
  * **Prioridad:** Baja (`low`).
  * **Objetivo:** Corregir el texto, validar que no rompa la aplicación y desplegar la nueva versión.

-----

## 7.2. Paso 1: Gestión de la Tarea (GitHub Issues)

Todo trabajo comienza con la definición de la tarea para asegurar la trazabilidad.

1.  Accedemos a la pestaña **Issues** del repositorio.
2.  Hacemos clic en **New Issue** y seleccionamos la template **Bug Report**.
3.  Rellenamos los datos:
      * **Title:** `Typo in Homepage title`
      * **Description:** "The word 'Weather' is misspelled as 'Wheater' in the H1 tag of the landing page."
4.  Asignamos las propiedades:
      * **Assignees:** (Nos asignamos a nosotros mismos).
      * **Labels:** `bug`, `fix`, `low`.
      * **Projects:** Weather Hub Project.
5.  En el **Project Board**, movemos la tarjeta creada de la columna **No Status** a **Todo**.

*(Imagen 7.1: Issue creada correctamente en GitHub)*

-----

## 7.3. Paso 2: Preparación del Entorno Local

Antes de tocar el código, preparamos nuestra máquina local.

1.  Abrimos la terminal en la raíz del proyecto.
2.  Nos aseguramos de estar en la rama principal y tener la última versión:
    ```bash
    git checkout trunk
    git pull origin trunk
    ```
3.  Creamos una nueva rama siguiendo la política de nombres (`task/descripcion`):
    ```bash
    git checkout -b task/fix-typo-homepage
    ```
4.  En el **Project Board**, movemos la tarea a la columna **In Progress**.

-----

## 7.4. Paso 3: Implementación y Validación Local (Pre-commit)

Realizamos la modificación en el código fuente.

1.  Localizamos el archivo a modificar.

      * *Ruta del archivo:* `[COMPLETAR: ej. app/templates/landing/index.html]`

2.  Editamos el código HTML/Template:

    **Antes:**

    ```html
    <h1>Bienvenido a Wheater Hub</h1>
    ```

    **Después:**

    ```html
    <h1>Bienvenido a Weather Hub</h1>
    ```

3.  Guardamos el archivo.

4.  Intentamos realizar el commit. Aquí entra en juego la **automatización local**. Al ejecutar el commit, el script de configuración que instalamos previamente invoca a **Pre-commit**.

    ```bash
    git add .
    git commit -m "fix: correct typo in homepage title"
    ```

    **¿Qué ocurre aquí?**
    El sistema ejecuta automáticamente los linters (ej. `flake8` o formateadores de HTML/JS). Si hubiéramos dejado espacios en blanco extra o código mal formateado, el commit fallaría.

*(Imagen 7.2: Hooks de pre-commit validando el código antes de permitir el commit)*

-----

## 7.5. Paso 4: Validación Remota (CI)

Una vez el cambio está commiteado en local, debemos validarlo contra la batería de tests en la nube.

1.  Subimos la rama al repositorio remoto:

    ```bash
    git push origin task/fix-typo-homepage
    ```

2.  Accedemos a la pestaña **Actions** en GitHub. Veremos que se ha disparado automáticamente un workflow asociado a nuestra rama.

      * *Workflow ejecutado:* `[COMPLETAR: Nombre exacto, ej. Run Tests & Linters]`

    El sistema está ejecutando los tests unitarios para asegurar que cambiar ese texto no ha roto ninguna funcionalidad.

*(Imagen 7.3: Validación exitosa de Integración Continua en la rama task)*

> **⚠️ IMPORTANTE:** No podemos proceder al siguiente paso hasta que todos los indicadores de GitHub Actions estén en **verde**.

-----

## 7.6. Paso 5: Integración (Merge Local)

A diferencia de otros flujos que usan Pull Requests en la plataforma, nuestra política exige **merge local** para mantener un historial lineal y controlado antes de subir a producción.

1.  Volvemos a la rama `trunk`:

    ```bash
    git checkout trunk
    ```

2.  (Opcional pero recomendado) Aseguramos que `trunk` no ha cambiado mientras trabajábamos:

    ```bash
    git pull origin trunk
    ```

3.  Fusionamos nuestra rama de tarea:

    ```bash
    git merge task/fix-typo-homepage
    ```

4.  Subimos el cambio definitivo a `trunk`:

    ```bash
    git push origin trunk
    ```

-----

## 7.7. Paso 6: Despliegue Automático (CD)

El push a `trunk` desencadena la fase final de la automatización.

1.  **Versionado Automático:** GitHub Actions detecta el push en trunk, analiza el mensaje del commit (`fix: ...`) y determina que debe crear una nueva versión (tag), por ejemplo, pasando de `v1.0.0` a `v1.0.1`.

2.  **Despliegue en Render:**

      * La plataforma **Render** está configurada para escuchar nuevos tags.
      * Al detectar `v1.0.1`, inicia el proceso de *Build* y *Deploy*.

*(Imagen 7.4: Panel de Render confirmando el despliegue de la nueva versión)*

3.  **Verificación Final:**
    Accedemos a la URL de producción (`https://weather-hub-1.onrender.com` o similar) y verificamos que el título ahora dice correctamente "Weather Hub".

*(Imagen 7.5: Resultado final en producción)*

-----

## 7.8. Paso 7: Cierre y Limpieza

Para mantener la higiene del proyecto:

1.  Movemos la Issue a la columna **Done** en el Project Board y la cerramos.

2.  Eliminamos la rama de trabajo temporal:

    ```bash
    # Borrado local
    git branch -d task/fix-typo-homepage

    # Borrado remoto
    git push origin --delete task/fix-typo-homepage
    ```

### Resumen del Ejercicio

Este ejercicio demuestra cómo un cambio tan simple como una letra sigue un proceso estricto de **7 pasos** que garantiza que:

1.  El cambio está documentado (Issue).
2.  El código cumple los estándares (Pre-commit).
3.  La funcionalidad es correcta (CI/Actions).
4.  El despliegue es automático y seguro (Render).