# Guía de Instalación y Despliegue de Zabbix Server en Azure (Debian)

Esta guía documenta el proceso paso a paso para la instalación de un servidor de monitoreo Zabbix (versión 7.4) sobre una Máquina Virtual en Microsoft Azure utilizando Debian como sistema operativo base.

## 1. Requisitos Previos y Dimensionamiento

Para este despliegue, se ha aprovisionado una Máquina Virtual (VM) en Azure con las siguientes características, pensadas para un entorno de monitoreo de alta demanda:

* **CPU:** 4 vCPUs
* **RAM:** 8-16 GB
* **Almacenamiento:** 500 GB (HDD/SSD)
* **Sistema Operativo:** Debian (Linux)

> **Nota de Dimensionamiento:** Estas especificaciones son robustas y están diseñadas para entornos con una gran cantidad de dispositivos (hosts) y métricas por segundo (NVPS). Para laboratorios pequeños o pruebas, 2 vCPU y 4GB de RAM suelen ser suficientes.

### 1.1 Conexión Inicial
La conexión se realiza mediante protocolo SSH. Se recomienda el uso de clientes como **MobaXterm** o PuTTY.

1.  Obtén la IP pública de tu VM desde el portal de Azure.
2.  Conéctate usando las credenciales de administrador proporcionadas al crear la VM.

---

## 2. Preparación del Sistema y Permisos (Sudoers)

En muchas imágenes limpias de Debian en la nube, el paquete `sudo` no viene preinstalado o el usuario no tiene permisos elevados por defecto.

1.  Accede como superusuario (root):
    ```bash
    su -
    # Ingresa la contraseña de root
    ```

2.  Instala el paquete `sudo`:
    ```bash
    apt update
    apt install sudo -y
    ```

3.  Edita el archivo de privilegios (sudoers):
    ```bash
    nano /etc/sudoers
    ```
    Ubica la sección `# User privilege specification` y agrega tu usuario debajo de root:

    ```text
    root    ALL=(ALL:ALL) ALL
    zabbix  ALL=(ALL:ALL) ALL
    ```
    *(Reemplaza `zabbix` por tu nombre de usuario real de la VM)*.

    <img width="1023" height="673" alt="Edición de Sudoers" src="https://github.com/user-attachments/assets/c85e316f-3738-454d-b697-4fa1bfcf2469" />

    > **Tip:** Para guardar en Nano usa `Ctrl + O` (Enter) y para salir `Ctrl + X`.

4.  Valida la configuración:
    Sal del modo root (`exit`) y prueba actualizar los repositorios con tu usuario:
    ```bash
    sudo apt update
    ```
    Si pide tu contraseña y descarga los paquetes, la configuración fue exitosa.

---

## 3. Instalación de Repositorios y Paquetes Zabbix

Descargaremos la última versión disponible desde el [sitio oficial de Zabbix](https://www.zabbix.com/la/download).

<img width="1630" height="664" alt="Selector de Zabbix" src="https://github.com/user-attachments/assets/31271cfa-087c-4929-8779-c57eb5350c5f" />

1.  **Descargar e instalar el repositorio de Zabbix:**
    ```bash
    sudo wget [https://repo.zabbix.com/zabbix/7.4/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.4+debian13_all.deb](https://repo.zabbix.com/zabbix/7.4/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.4+debian13_all.deb)
    sudo dpkg -i zabbix-release_latest_7.4+debian13_all.deb
    sudo apt update
    ```

2.  **Instalar servidor, frontend y agente:**
    Este comando instala el servidor Zabbix con soporte para PostgreSQL, el frontend web con Nginx/Apache (según configuración) y PHP.
    ```bash
    sudo apt install zabbix-server-pgsql zabbix-frontend-php php8.4-pgsql zabbix-apache-conf zabbix-sql-scripts zabbix-agent2 -y
    ```

3.  **(Opcional) Instalar Plugins adicionales:**
    Si planeas monitorear bases de datos específicas:
    ```bash
    sudo apt install zabbix-agent2-plugin-mongodb zabbix-agent2-plugin-mssql zabbix-agent2-plugin-postgresql -y
    ```

---

## 4. Instalación y Configuración de Base de Datos (PostgreSQL)

Zabbix requiere una base de datos para almacenar configuraciones y datos históricos.

1.  **Instalar PostgreSQL:**
    ```bash
    sudo apt install postgresql postgresql-contrib -y
    ```

2.  **Verificar el servicio:**
    ```bash
    sudo systemctl status postgresql
    ```
    <img width="1115" height="265" alt="Status Postgres" src="https://github.com/user-attachments/assets/c7a86ef6-f939-44c3-be2e-b2f8f38bd279" />

3.  **Crear Usuario y Base de Datos para Zabbix:**
    Ejecuta los siguientes comandos para crear el rol y la DB.
    
    > **⚠️ Importante:** Cambia `admin123` por una contraseña segura en entornos de producción.

    ```bash
    # Crear usuario de BD
    sudo -u postgres createuser --pwprompt zabbix
    # (Ingresa la contraseña cuando se te solicite)

    # Crear la base de datos propietaria
    sudo -u postgres createdb -O zabbix zabbix
    ```

4.  **Importar el esquema inicial:**
    Importamos la estructura de tablas necesaria para que Zabbix funcione.
    ```bash
    zcat /usr/share/zabbix/sql-scripts/postgresql/server.sql.gz | sudo -u zabbix psql zabbix
    ```

---

## 5. Configuración del Servidor Zabbix

Ahora debemos decirle a Zabbix cómo conectarse a la base de datos que acabamos de crear.

1.  Edita el archivo de configuración:
    ```bash
    sudo nano /etc/zabbix/zabbix_server.conf
    ```

2.  Busca la variable `DBPassword`, descoméntala (borra el `#`) y agrega la contraseña que configuraste en PostgreSQL:
    ```ini
    DBPassword=admin123
    ```

    <img width="1473" height="880" alt="Configuración DBPassword" src="https://github.com/user-attachments/assets/5cb74d7f-8a7a-48c6-8e18-b6c079e105c8" />

3.  **Reiniciar y Habilitar Servicios:**
    Reiniciamos los servicios para aplicar cambios y los habilitamos para que inicien automáticamente al arrancar el servidor.
    ```bash
    sudo systemctl restart zabbix-server zabbix-agent2 apache2
    sudo systemctl enable zabbix-server zabbix-agent2 apache2
    ```

---

## 6. Configuración del Frontend Web (Solución de Idioma)

Accede a la interfaz web mediante: `http://<TU_IP_PUBLICA>/zabbix`.

> **Nota de Azure:** Asegúrate de tener el puerto **80 (HTTP)** abierto en el *Network Security Group (NSG)* de tu máquina virtual en el portal de Azure.

Al entrar, es posible que veas una advertencia sobre el idioma o que solo te permita seleccionar inglés. Para habilitar español:

1.  En la terminal, reconfigura los locales:
    ```bash
    sudo dpkg-reconfigure locales
    ```
    <img width="1487" height="823" alt="Locales Menu" src="https://github.com/user-attachments/assets/eb958289-8dbf-4f93-a971-0381cc6ac524" />

2.  Busca y selecciona (con la barra espaciadora) `es_ES.UTF-8`.
    <img width="1333" height="729" alt="Seleccion ES" src="https://github.com/user-attachments/assets/982c00f3-d034-4cef-a3af-21de418bd73f" />

3.  Presiona `Tab` para ir a "Aceptar" y luego selecciona `es_ES.UTF-8` como predeterminado.
4.  Reinicia Apache para que tome los cambios:
    ```bash
    sudo systemctl restart apache2
    ```
5.  Recarga la página web (`F5`). Ahora podrás seleccionar Español.

---

## 7. Asistente de Instalación Web

Sigue los pasos del asistente gráfico:

1.  **Verificación de pre-requisitos:** Asegúrate de que todos los valores estén en estado **OK** (verde).
    <img width="1190" height="683" alt="Prerrequisitos" src="https://github.com/user-attachments/assets/3eb77de1-3d13-4dec-9f60-0e10201d4097" />

2.  **Conexión a Base de Datos:**
    * Ingresa la contraseña que creaste para PostgreSQL (`admin123` en este ejemplo).
    <img width="1185" height="694" alt="DB Setup Web" src="https://github.com/user-attachments/assets/8030e3e2-a2d4-4a8d-b18b-402f67f0db19" />

3.  **Configuración del Servidor:**
    * **Name:** Asigna un nombre a tu instancia (ej. "Zabbix Azure").
    * **Time zone:** Selecciona tu zona horaria local.
    * **Theme:** Elige el tema visual de tu preferencia.

4.  **Resumen y Finalización:**
    Revisa la configuración y finaliza la instalación.
    <img width="1194" height="689" alt="Resumen" src="https://github.com/user-attachments/assets/1e5c7b50-615b-44ac-85db-e36c447908c7" />

---

## 8. Acceso Final

Una vez completada la instalación, verás la pantalla de inicio de sesión.

<img width="1056" height="747" alt="Login" src="https://github.com/user-attachments/assets/ffbac28a-fe26-45ab-8e3b-3101a56dd6b1" />

**Credenciales por defecto:**
* **Usuario:** `Admin` (La 'A' debe ser mayúscula).
* **Contraseña:** `zabbix`

Al ingresar, verás el Dashboard principal de Zabbix.

<img width="1803" height="837" alt="Dashboard" src="https://github.com/user-attachments/assets/77b8e56a-df93-4538-8ca7-42d4623066fb" />

---
**¡Instalación Completada Exitosamente!**
