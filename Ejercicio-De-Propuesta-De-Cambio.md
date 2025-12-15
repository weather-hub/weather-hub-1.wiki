# 7. Ejercicio de Propuesta de Cambio

Este apartado documenta un ciclo de desarrollo completo para ilustrar de forma práctica la política de gestión de la configuración y el flujo de trabajo del equipo **Weather Hub**.

El ejercicio consiste en cambiar una palabra en la página de inicio de la aplicación. A pesar de la simplicidad técnica del cambio, se seguirán **rigurosamente** todos los pasos de calidad, validación y despliegue definidos en el proyecto.

---

## 7.1. Escenario del Cambio

Para contextualizar el trabajo, definimos los parámetros iniciales:

| Propiedad | Detalle |
| :--- | :--- |
| **Problema detectado** | El mensaje de "página no encontrada" es poco intuitivo. |
| **Tipo de cambio** | `Task` |
| **Prioridad** | 🟢 Baja (`low`) |
| **Objetivo** | Corregir el texto, validar que no rompa la aplicación y desplegar la nueva versión. |

---

## 7.2. Paso 1: Gestión de la Tarea (GitHub Issues)

Todo trabajo comienza con la definición de la tarea para asegurar la trazabilidad.

1.  Accedemos a la pestaña **Issues** del repositorio.
2.  Hacemos clic en **New Issue** y seleccionamos la template **Unplanned Work Template**.
3.  **Rellenamos los datos:**
    * **TITLE:** Arreglar el mensaje de una página `Not Found`.
    * **Issue / Urgency Description:** El mensaje `Not Found` no ayuda nada al usuario.
    * **Source of the Request:** Customer.
    * **Impact & Blockers:** No Aplica.
    * **Immediate Mitigation / Proposed Action:** No Aplica.
    * **Preliminary Root Cause:** Arreglo para la entrega.
4.  **Asignamos las propiedades:**
    * **Assignees:** (Nos asignamos a nosotros mismos).
    * **Labels:** `task`, `fix`, `low`, `incidence`.
    * **Projects:** Weather Hub Project.
5.  En el **Project Board**, movemos la tarjeta creada de la columna **No Status** a **Todo**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/13597f5c-b5d1-414a-8090-ef6b2ee4367e" alt="Creación de Issue en GitHub" width="300" />
</p>

---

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
    git checkout -b task/fix-notfound-message
    ```
4.  En el **Project Board**, movemos la tarea a la columna **In Progress**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d7779ea9-95f9-4814-a0be-e69e3336a224" alt="Project Board in Progress" width="300" />
</p>

---

## 7.4. Paso 3: Implementación y Validación Local (Pre-commit)

Realizamos la modificación en el código fuente.

1.  **Localizamos el archivo a modificar:**
    * Ruta: `app/templates/404.html`

2.  **Editamos el código HTML/Template:**

    **🔴 Antes (línea 37 a 39)**
    ```html
    <p class="lead">
      Page Not Found.
    </p>
    ```

    **🟢 Después**
    ```html
    <p class="lead">
      Page Not Found. The page probably does not exist, check the url you wrote!!!
    </p>
    ```

3.  Guardamos el archivo.

4.  **Intentamos realizar el commit.** Aquí entra en juego la **automatización local**. Al ejecutar el commit, el script de configuración invoca a **Pre-commit**.

    ```bash
    git add .
    git commit -m "fix: correct the not found message"
    ```

    > **¿Qué ocurre aquí?**
    > El sistema ejecuta automáticamente los linters (ej. `flake8` o formateadores). Si dejamos espacios en blanco extra o código mal formateado, el commit fallará.

    *Podemos ver que falló debido a un espacio en blanco y el sistema lo formateó automáticamente:*

    <p align="center">
      <img src="https://github.com/user-attachments/assets/f889bfbe-1c0c-4356-95d9-6d5cc864a73a" alt="Fallo de Pre-commit" />
    </p>

    Ahora, repetimos el comando:

    ```bash
    git add .
    git commit -m "fix: correct the not found message"
    ```

    <p align="center">
      <img src="https://github.com/user-attachments/assets/9df8bc16-2d0a-4130-82a6-bdd5550248a0" alt="Commit Exitoso" />
    </p>

    *El proceso ha finalizado con éxito.*

    > **Nota:** Este paso podría omitirse usando `git commit --no-verify`, pero si no se pasan los tests en local, fallarán posteriormente en los Actions de GitHub, obligándonos a rehacer el trabajo.

---

## 7.5. Paso 4: Validación Remota (CI)

Una vez el cambio está commiteado en local, debemos validarlo contra la batería de tests en la nube.

1.  Subimos la rama al repositorio remoto:
    ```bash
    git push --set-upstream origin task/fix-notfound-message
    ```

2.  Accedemos a la pestaña **Actions** en GitHub. Veremos que se han disparado los workflows asociados.
    * *Nota:* Se disparan porque la rama sigue la nomenclatura `task/*` o `feature/*`.

    <p align="center">
      <img src="https://github.com/user-attachments/assets/3c8db702-204a-4c56-ab9f-8533fbe08a74" alt="Github Actions Running" />
    </p>

    > **⚠️ IMPORTANTE:** No podemos proceder al siguiente paso hasta que todos los indicadores de GitHub Actions estén en **verde**.

    <p align="center">
      <img src="https://github.com/user-attachments/assets/78388657-3629-431c-8cd6-9a0a3823c17a" alt="Github Actions Success" />
    </p>

---

## 7.6. Paso 5: Integración (Merge Local)

A diferencia de otros flujos que usan Pull Requests en la plataforma, nuestra política exige **merge local** para mantener un historial lineal y controlado antes de subir a producción.

1.  Volvemos a la rama `trunk`:
    ```bash
    git checkout trunk
    ```

2.  (Opcional pero recomendado) Aseguramos que `trunk` está actualizado:
    ```bash
    git pull origin trunk
    ```

3.  Fusionamos nuestra rama de tarea:
    ```bash
    git merge task/fix-notfound-message
    ```

4.  Subimos el cambio definitivo a `trunk`:
    ```bash
    git push
    ```

    > *Si hubieran llegado cambios a trunk antes que el nuestro, habríamos tenido que hacer un rebase, subir cambios a nuestra rama para pasar Actions nuevamente y luego fusionar.*

---

## 7.7. Paso 6: Despliegue Automático (CD)

El push a `trunk` desencadena la fase final de la automatización.

1.  **Versionado Automático:** GitHub Actions detecta el push, analiza el mensaje (`fix: ...`) y crea una nueva versión (tag), por ejemplo, pasando de `v1.0.0` a `v1.0.1`.

    <p align="center">
      <img src="https://github.com/user-attachments/assets/983a6033-eeab-420e-9667-a6c7d99a458c" alt="Versionado Automático" width="400" />
    </p>

2.  **Despliegue en Render:** La plataforma recibe la orden de desplegar la nueva versión inmediatamente.

3.  **Verificación Final:** Accedemos a la URL de preproducción (`https://weather-hub-1-trunk.onrender.com`) y verificamos que el título ahora dice correctamente "Weather Hub".

    <p align="center">
      <img src="https://github.com/user-attachments/assets/69157ef0-0cba-46f8-9005-8a10829c66fb" alt="Verificación Render" />
    </p>

---

## 7.8. Paso 7: Cierre y Limpieza

Para mantener la higiene del proyecto:

1.  Movemos la Issue a la columna **Done** en el Project Board y la cerramos.
2.  Eliminamos la rama de trabajo temporal:

    ```bash
    # Borrado local
    git branch -d task/fix-notfound-message

    # Borrado remoto
    git push origin --delete task/fix-notfound-message
    ```

### Resumen del Ejercicio

Este ejercicio demuestra cómo un cambio tan simple sigue un proceso estricto de **7 pasos** que garantiza:

1.  ✅ Documentación (Issue).
2.  ✅ Estándares de código (Pre-commit).
3.  ✅ Funcionalidad correcta (CI/Actions).
4.  ✅ Despliegue automático y seguro (Render).

> **Importante:** Para llevar el cambio a producción (rama `Main`), se realiza un `git merge` local y luego un `push`. Las políticas impiden el merge automático directo demostrado aquí para trunk.