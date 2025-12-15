
## Herramientas y Versiones Base

Independientemente del método de virtualización elegido, el proyecto depende de las siguientes versiones base para su correcto funcionamiento en sistemas **Ubuntu 22.04 LTS** o superior:

| Componente   | Versión Recomendada | Función                                                       |
| :----------- | :------------------ | :------------------------------------------------------------ |
| **Python** | 3.12+               | Lenguaje de programación principal.                           |
| **MariaDB** | 10.6+               | Base de datos relacional.                                     |
| **Flask** | 3.x                 | Framework web (Backend).                                      |
| **Rosemary** | Custom CLI          | Herramienta propia de gestión del ciclo de vida del proyecto. |

---

## Script de Instalación Automática (Opcional)

Para agilizar la puesta en marcha, existe un script interactivo que orquesta la instalación y despliegue local de cualquiera de los tres métodos siguientes. Hay que tener en cuenta que para su uso en el entorno lcoal (sin docker ni vagrant) hace falta tener la base de datos ya creada. No obstante, agiliza mucho el proceso de desarrollo.

```bash
./weather_hub_manager.sh
````

*Nota: Se recomienda leer los apartados siguientes para comprender en profundidad la arquitectura y los pasos técnicos que el script realiza. Y ver las instrucciones de instalación de la base de datos*

-----

## Método A: Instalación Manual (Nativa)

Este método ofrece el mayor rendimiento al ejecutarse directamente sobre el hardware del host, pero requiere una configuración más minuciosa de los servicios del sistema.

### 1\. Preparación del Sistema

Actualiza los índices del sistema e instala las herramientas necesarias para entornos virtuales Python.

```bash
sudo apt update -y && sudo apt upgrade -y
sudo apt install python3.12-venv -y
```

### 2\. Clonado del Repositorio

> **¿Eres estudiante de la asignatura EGC?**
> Recuerda clonar tu *fork* propio derivado del repositorio de la asignatura para realizar las prácticas, en lugar del oficial `diverso-lab`.

```bash
# Opción Estudiantes (Recomendada para prácticas)
git clone git@github.com:[TU_USUARIO]/weather-hub-1.git
cd weather-hub-1

# Opción Oficial (Solo referencia)
# git clone [https://github.com/weather-hub/weather-hub-1](https://github.com/weather-hub/weather-hub-1)
# cd weather-hub-1
```

### 3\. Configuración de la Base de Datos (MariaDB)

**3.1. Instalación del servicio**
Si ya tienes MariaDB instalado (ej. en la VM de la asignatura), salta al paso de configuración.

```bash
sudo apt install mariadb-server -y
sudo systemctl start mariadb
```

**3.2. Configuración de seguridad**
Ejecuta el script de seguridad y responde con los valores recomendados a continuación:

```bash
sudo mysql_secure_installation
```

  * **Enter current password for root:** *(Presiona Intro para ninguna)*
  * **Switch to unix\_socket authentication:** `Y`
  * **Change the root password?:** `Y`
      * *New password:* `weather-hub-1_root_password`
      * *Re-enter:* `weather-hub-1_root_password`
  * **Remove anonymous users?:** `Y`
  * **Disallow root login remotely?:** `Y`
  * **Remove test database?:** `Y`
  * **Reload privilege tables now?:** `Y`

**3.3. Creación de Bases de Datos y Usuarios**
Accede a la consola de MariaDB (`sudo mysql -u root -p`) usando la contraseña que acabas de definir y ejecuta:

```sql
CREATE DATABASE uvlhubdb;
CREATE DATABASE uvlhubdb_test;
CREATE USER 'weatherhub_db_user'@'localhost' IDENTIFIED BY 'weatherhub_db_password';
GRANT ALL PRIVILEGES ON uvlhubdb.* TO 'weatherhub_db_user'@'localhost';
GRANT ALL PRIVILEGES ON uvlhubdb_test.* TO 'weatherhub_db_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 4\. Configuración del Entorno de la Aplicación

**4.1. Variables de Entorno**
Copia la plantilla base para generar tu archivo de configuración local:

```bash
cp .env.local.example .env
```

**4.2. Ignorar módulo Webhook**
El módulo `webhook` solo es necesario en producción/Docker. Para evitar errores en local, lo excluimos de la carga inicial:

```bash
echo "webhook" > .moduleignore
```

### 5\. Dependencias Python y Rosemary

Creamos el entorno virtual, actualizamos `pip` e instalamos el proyecto en **modo editable**. Esto último es crucial para que los cambios en la herramienta CLI **Rosemary** se apliquen sin reinstalar.

```bash
python3.12 -m venv venv
source venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
pip install -e ./
```

*Verificación: Ejecuta `rosemary` en la terminal para ver la lista de comandos disponibles.*

### 6\. Ejecución y Despliegue

Aplica las migraciones, puebla la base de datos con datos de prueba (seeds) y levanta el servidor de desarrollo.

```bash
flask db upgrade
rosemary db:seed
flask run --host=0.0.0.0 --reload --debug
```

  * **Acceso:** `http://localhost:5000`
  * **--host=0.0.0.0:** Permite acceso desde red externa.
  * **--reload:** Reinicia el servidor al detectar cambios en el código.
  * **--debug:** Muestra errores detallados en el navegador.

-----

## Método B: Instalación con Docker

Este es el método preferido para mantener un entorno limpio, encapsulando la app y la BBDD en contenedores.

**Requisitos:** Docker Engine y Docker Compose instalados.

### 1\. Configuración del Entorno

Utiliza la plantilla específica para Docker:

```bash
cp .env.docker.example .env
```

### 2\. Ejecución de Contenedores

Levanta los servicios definidos en el archivo de desarrollo en segundo plano (`-d`):

```bash
docker compose -f docker/docker-compose.dev.yml up -d
```

### 3\. Verificación

Comprueba que los contenedores están activos:

```bash
docker ps
```

  * **Acceso:** `http://localhost` (Puerto 80)

### 4\. Gestión del Ciclo de Vida

  * **Detener contenedores:**

    ```bash
    docker compose -f docker/docker-compose.dev.yml down
    ```

  * **Detener y eliminar volúmenes (Limpieza total):**
    *Útil para reiniciar la base de datos desde cero si hay conflictos.*

    ```bash
    docker compose -f docker/docker-compose.dev.yml down -v
    ```

  * **Reconstruir imágenes:**
    *Necesario tras modificar `Dockerfile` o configuración.*

    ```bash
    docker compose -f docker/docker-compose.dev.yml up -d --build
    ```

-----

## Método C: Instalación con Vagrant

Proporciona una máquina virtual (VM) Ubuntu completa y aislada, provisionada automáticamente con Ansible.

**Requisitos:** Vagrant, Ansible y VirtualBox instalados.

### 1\. Limpieza Preventiva (Importante)

> **¡Precaución\!** Vagrant es sensible a permisos de archivos preexistentes. Antes de iniciar, elimina las siguientes carpetas si se generaron localmente para evitar conflictos de montaje:

```bash
rm -r uploads
rm -r rosemary.egg-info
rm app.log*
```

### 2\. Inicio y Aprovisionamiento

Todas las operaciones de Vagrant deben ejecutarse **dentro de la carpeta `vagrant/`**.

```bash
cd vagrant
cp .env.vagrant.example .env
vagrant up
```

*El comando `vagrant up` descargará la imagen, creará la VM e instalará todas las dependencias automáticamente.*

  * **Acceso Web:** `http://localhost:5000`

### 3\. Operación dentro de la VM

Para ejecutar comandos de mantenimiento (como `rosemary` o scripts de Python), debes conectarte vía SSH:

```bash
vagrant ssh
# Para salir de la consola de la VM: exit
```

### 4\. Gestión del Ciclo de Vida

  * **Reprovisionar (Si la VM está encendida):**
    Úsalo si has hecho cambios en la configuración y necesitas reaplicarlos.

    ```bash
    vagrant up --provision
    ```

  * **Reiniciar y Reprovisionar:**

    ```bash
    vagrant reload --provision
    ```

  * **Apagar la VM:**

    ```bash
    vagrant halt
    ```

  * **Destruir la VM (Eliminación total):**
    Para eliminar la máquina y sus metadatos (limpieza profunda).

    ```bash
    vagrant destroy
    rm -r .vagrant
    ```

-----

## Verificación del Sistema

Independientemente del método utilizado, el entorno se considera operativo si:

1.  **Acceso Web:** La interfaz carga en el navegador (`localhost` o `localhost:5000`).
2.  **Datos:** Los datos de prueba (seeds) son visibles en la aplicación.
3.  **CLI:** El comando `rosemary` responde correctamente en la terminal (o dentro del contenedor/VM).

<!-- end list -->
