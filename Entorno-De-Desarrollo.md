

### 6\. Entorno de Desarrollo

El desarrollo de **Weather Hub** (UVLHub) se sustenta en un stack tecnológico robusto y estandarizado, diseñado para garantizar la reproducibilidad del entorno entre los distintos miembros del equipo. El sistema base está construido sobre **Python 3.12** utilizando **Flask** como framework web y **MariaDB** como sistema de gestión de bases de datos relacional.

Para mitigar los clásicos problemas de discrepancia de configuraciones ("en mi máquina funciona"), el equipo ha habilitado tres estrategias de despliegue en local: **Instalación Manual (nativa)**, **Docker** y **Vagrant**. Además, para agilizar la puesta en marcha, se ha desarrollado un **script interactivo de instalación** que orquesta estos procesos.

A continuación, se detallan los requisitos, versiones y procedimientos para cada modalidad.

#### 6.1. Herramientas y Versiones Base

Independientemente del método de virtualización elegido, el proyecto depende de las siguientes versiones base para su correcto funcionamiento en sistemas Ubuntu 22.04 LTS o superior:

| Componente   | Versión Recomendada | Función                                                       |
| :----------- | :------------------ | :------------------------------------------------------------ |
| **Python**   | 3.12+               | Lenguaje de programación principal.                           |
| **MariaDB**  | 10.6+               | Base de datos relacional.                                     |
| **Flask**    | 3.x                 | Framework web (Backend).                                      |
| **Rosemary** | Custom CLI          | Herramienta propia de gestión del ciclo de vida del proyecto. |
| **Docker**   | Latest              | Contenerización (opcional).                                   |
| **Vagrant**  | Latest              | Virtualización completa (opcional).                           |

#### 6.2. Automatización: Script de Instalación Interactivo

Con el objetivo de reducir la curva de entrada para nuevos desarrolladores, el equipo ha implementado un script de bash interactivo localizado en la raíz del proyecto. Este script detecta el sistema operativo, verifica dependencias y guía al usuario para configurar el entorno deseado (Docker, Local o Vagrant) automáticamente.

Para ejecutarlo:

```bash
./setup_environment.sh
```

*Nota: Aunque se recomienda el uso del script, a continuación se documentan los pasos técnicos detallados de cada método para garantizar la comprensión profunda de la arquitectura del sistema.*

-----

#### 6.3. Método A: Instalación Manual (Nativa en Linux)

Este método ofrece el mayor rendimiento al ejecutarse directamente sobre el hardware del host, pero requiere una configuración más minuciosa de los servicios del sistema.

**1. Preparación del Sistema y Repositorio**
Primero, es necesario actualizar los índices del sistema y clonar el repositorio correspondiente al fork del equipo (evitando el repositorio oficial `diverso-lab` para asegurar que se trabaja sobre la versión académica):

```bash
sudo apt update -y && sudo apt upgrade -y
git clone git@github.com:[USUARIO]/uvlhub_practicas.git
cd uvlhub_practicas
```

**2. Configuración de la Base de Datos (MariaDB)**
La persistencia de datos es crítica. Se instala el servicio y se asegura mediante `mysql_secure_installation`, estableciendo políticas de seguridad como la deshabilitación del login remoto de root y la eliminación de bases de datos de prueba.

Posteriormente, se crean la base de datos y el usuario con privilegios específicos:

```sql
CREATE DATABASE uvlhubdb;
CREATE DATABASE uvlhubdb_test;
CREATE USER 'uvlhubdb_user'@'localhost' IDENTIFIED BY 'uvlhubdb_password';
GRANT ALL PRIVILEGES ON uvlhubdb.* TO 'uvlhubdb_user'@'localhost';
FLUSH PRIVILEGES;
```

**3. Configuración del Entorno Python y Dependencias**
El proyecto utiliza un entorno virtual (`venv`) para aislar las dependencias. Es crucial la instalación de **Rosemary**, nuestra herramienta CLI de gestión. Se instala en **modo editable (`-e`)**, lo que permite que cualquier cambio en el código de la herramienta se refleje inmediatamente sin necesidad de reinstalar.

```bash
# Crear entorno y activar
python3.12 -m venv venv
source venv/bin/activate

# Instalar dependencias y Rosemary
pip install --upgrade pip
pip install -r requirements.txt
pip install -e ./
```

**4. Despliegue de la Aplicación**
Finalmente, se configuran las variables de entorno (copiando `.env.local.example`), se ignoran módulos innecesarios para desarrollo local (como `webhook`) y se puebla la base de datos:

```bash
flask db upgrade      # Aplicar migraciones
rosemary db:seed      # Poblar con datos de prueba (Seeds)
flask run --host=0.0.0.0 --reload --debug
```

El servidor estará disponible en `http://localhost:5000`.

-----

#### 6.4. Método B: Instalación con Docker (Contenerización)

Este es el método preferido para mantener un entorno limpio, ya que encapsula tanto la aplicación como la base de datos en contenedores aislados, eliminando conflictos de versiones en el sistema operativo anfitrión.

**Requisitos previos:** Tener instalado Docker Engine y Docker Compose.

**Procedimiento:**

1.  **Variables de Entorno:** Se configura el fichero `.env` a partir de la plantilla específica para Docker:

    ```bash
    cp .env.docker.example .env
    ```

2.  **Orquestación de Contenedores:** Utilizamos `docker-compose` apuntando al fichero de desarrollo (`docker-compose.dev.yml`). Esto levanta los servicios en segundo plano (`-d`):

    ```bash
    docker compose -f docker/docker-compose.dev.yml up -d
    ```

    Si se realizan cambios en los `Dockerfile` o en la configuración, es necesario reconstruir las imágenes añadiendo el flag `--build`.

3.  **Gestión del Ciclo de Vida:**
    Para detener el entorno y asegurar que no queden volúmenes huérfanos (que podrían mantener configuraciones de base de datos antiguas y causar conflictos), utilizamos:

    ```bash
    docker compose -f docker/docker-compose.dev.yml down -v
    ```

El sistema estará accesible directamente en el puerto 80 (`http://localhost`) gracias a la configuración del proxy inverso interno de los contenedores.

-----

#### 6.5. Método C: Instalación con Vagrant (Virtualización Completa)

Para los miembros del equipo que requieren un aislamiento total o que no utilizan Linux nativamente, Vagrant proporciona una máquina virtual (VM) Ubuntu completa pre-provisionada con **Ansible**.

**Precauciones Iniciales:**
Debido a la sensibilidad de Vagrant con los permisos de archivos sincronizados, es imperativo eliminar carpetas generadas localmente antes de iniciar la máquina para evitar conflictos de montaje:

```bash
rm -r uploads rosemary.egg-info app.log*
```

**Procedimiento:**

1.  **Inicialización:** Todas las operaciones se realizan desde el directorio `vagrant/`.

    ```bash
    cd vagrant
    cp .env.vagrant.example .env
    vagrant up
    ```

    El comando `vagrant up` descarga la imagen base, crea la VM y ejecuta los playbooks de Ansible que instalan automáticamente MariaDB, Python y las dependencias necesarias.

2.  **Acceso y Operación:**
    Para interactuar con la aplicación (ejecutar comandos de `rosemary` o scripts de mantenimiento), se debe acceder mediante SSH a la máquina virtual:

    ```bash
    vagrant ssh
    ```

    Si la máquina virtual requiere reprovisionamiento (por cambios en la configuración del sistema), se utiliza `vagrant reload --provision`.

-----

#### 6.6. Verificación del Sistema

Independientemente del método utilizado, el criterio de éxito para confirmar que el entorno de desarrollo está operativo incluye:

1.  **Acceso Web:** La interfaz de usuario carga correctamente en el navegador (`localhost`).
2.  **Integridad de Datos:** Los datos de prueba (seeds) son visibles en la aplicación.
3.  **CLI Operativo:** El comando `rosemary` responde en la terminal listando las opciones disponibles.

Esta flexibilidad en el entorno de desarrollo ha permitido que todos los miembros del equipo, independientemente de su hardware o sistema operativo base, contribuyan al código de forma efectiva y sin fricciones de configuración.