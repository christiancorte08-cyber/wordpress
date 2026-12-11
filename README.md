
# Despliegue de WordPress sobre Pila LEMP (Nginx, MariaDB y PHP-FPM) en CentOS Stream 10

Documentación técnica detallada del proceso de configuración del servidor web **Nginx**, motor de base de datos **MariaDB**, procesador **PHP-FPM**, ajustes de seguridad **SELinux** y puesta en marcha de **WordPress** en **CentOS Stream 10** (conviviendo con Apache en el puerto 80 mediante el puerto `8080`).

---

## 1. Configuración del Bloque de Servidor (VirtualHost) en Nginx

En este paso se define cómo Nginx debe atender las peticiones HTTP hacia la carpeta raíz de WordPress y cómo debe delegar la ejecución de archivos `.php` hacia el socket de PHP-FPM.

### 1.1 Crear el archivo `wordpress.conf`
Abre o crea el archivo de configuración dentro del directorio de sitios de Nginx:

```bash
sudo vi /etc/nginx/conf.d/wordpress.conf
```

Presiona la tecla **`i`** para entrar en modo de inserción (`INSERT`) y agrega el siguiente bloque:

```nginx
server {
    listen 8080;
    server_name nexora.local www.nexora.local;
    root /var/www/html/wordpress;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location = /favicon.ico {
        log_not_found off;
        access_log off;
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico)$ {
        expires max;
        log_not_found off;
    }

    location = /robots.txt {
        allow all;
        log_not_found off;
        access_log off;
    }

    location ~ \.php$ {
        include /etc/nginx/fastcgi_params;
        fastcgi_pass unix:/run/php-fpm/www.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```

#### Detalle de directivas utilizadas:
* **`listen 8080;`**: Configura Nginx en el puerto `8080` para evitar conflicto de puertos si Apache (`httpd`) ocupa el puerto `80`. *(Si Nginx es el único servidor web, se utiliza `listen 80;`)*.
* **`server_name`**: Define el dominio o subdominios del proyecto (`nexora.local`). Si se accede únicamente mediante IP, esta línea puede omitirse.
* **`root`**: Indica el directorio físico donde residen los archivos de WordPress (`/var/www/html/wordpress`).
* **`try_files $uri $uri/ /index.php?$args;`**: Permite que los enlaces permanentes (*permalinks*) amigables de WordPress funcionen redirigiendo las rutas al controlador frontal `index.php`.
* **`location ~ \.php$`**: Intercepta todas las peticiones de scripts PHP y las envía vía FastCGI al socket local `/run/php-fpm/www.sock`.

Para guardar y salir de `vi`: presiona **`Esc`**, escribe **`:wq!`** y presiona **`Enter`**.

### 1.2 Ajustar el puerto por defecto de Nginx y abrir el Firewall
Si Nginx escucha en el puerto `8080`, actualiza también el bloque por defecto en `nginx.conf` y habilita el puerto en `firewalld`:

```bash
# Cambiar puerto por defecto de 80 a 8080 en nginx.conf
sudo sed -i 's/listen       80;/listen       8080;/g' /etc/nginx/nginx.conf
sudo sed -i 's/listen       \[::\]:80;/listen       [::]:8080;/g' /etc/nginx/nginx.conf

# Abrir puerto 8080 en el firewall permanentemente
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

### 1.3 Validar sintaxis y habilitar Nginx
```bash
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl restart nginx
sudo systemctl status nginx --no-pager
```

> **Verificación:** `nginx -t` debe devolver `syntax is ok` y `test is successful`. El estado del servicio debe mostrarse como `active (running)`.

---

## 2. Instalación y Configuración de PHP-FPM

En **CentOS Stream 10**, PHP-FPM viene configurado por defecto bajo el usuario `apache`. Para evitar el error **`502 Bad Gateway`**, se instalan las extensiones requeridas por WordPress y se asigna la propiedad del socket a `nginx`.

```bash
# Instalar PHP y extensiones necesarias para WordPress
sudo dnf install -y php php-fpm php-mysqlnd php-gd php-xml php-mbstring php-json php-zip

# Cambiar el usuario y grupo del pool de PHP-FPM de apache a nginx
sudo sed -i 's/^user = apache/user = nginx/g' /etc/php-fpm.d/www.conf
sudo sed -i 's/^group = apache/group = nginx/g' /etc/php-fpm.d/www.conf
sudo sed -i 's/^;listen.owner = nobody/listen.owner = nginx/g' /etc/php-fpm.d/www.conf
sudo sed -i 's/^;listen.group = nobody/listen.group = nginx/g' /etc/php-fpm.d/www.conf
sudo sed -i 's/^;listen.mode = 0660/listen.mode = 0660/g' /etc/php-fpm.d/www.conf

# Ajustar permisos de sesiones PHP e iniciar servicios
sudo chown -R root:nginx /var/lib/php/session
sudo systemctl enable --now php-fpm
sudo systemctl restart php-fpm nginx
```

> **Verificación:** Ejecuta `ls -la /run/php-fpm/www.sock` y confirma que el propietario y grupo del socket son `nginx nginx`.

---

## 3. Instalación y Configuración de la Base de Datos (MariaDB)

CentOS Stream 10 utiliza **MariaDB** como motor de base de datos relacional compatible con MySQL.

### 3.1 Instalar y activar MariaDB
```bash
sudo dnf install -y mariadb-server
sudo systemctl enable --now mariadb
```

### 3.2 Crear la base de datos y el usuario de WordPress
Ingresa a la consola administrativa de MariaDB:

```bash
sudo mariadb -u root
```

Dentro del prompt `MariaDB [(none)]>`, ejecuta las siguientes sentencias SQL:

```sql
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'usuario_wp'@'localhost' IDENTIFIED BY 'ContraseñaSegura123!';
GRANT ALL PRIVILEGES ON wordpress.* TO 'usuario_wp'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### Detalle de las sentencias SQL:
* **`CREATE DATABASE wordpress ...`**: Crea la base de datos con codificación `utf8mb4` (soporte completo para caracteres especiales y emojis).
* **`CREATE USER`**: Crea un usuario dedicado restringido exclusivamente a conexiones locales (`localhost`).
* **`GRANT ALL PRIVILEGES`**: Otorga control total al usuario sobre las tablas de la base de datos `wordpress` sin darle acceso a otras bases del sistema.
* **`FLUSH PRIVILEGES`**: Recarga la tabla de permisos en memoria para aplicar los cambios al instante.

> **Verificación:** Cada sentencia debe responder `Query OK`. Puedes comprobar los permisos con `SHOW GRANTS FOR 'usuario_wp'@'localhost';`.

---

## 4. Permisos del Sistema de Archivos y Políticas SELinux

En **CentOS Stream 10**, el módulo de seguridad **SELinux** restringe por defecto tanto la escritura de archivos por parte del servidor web como las conexiones de red entre PHP y la base de datos.

```bash
# Asignar propiedad y permisos estándar de lectura/ejecución a Nginx
sudo chown -R nginx:nginx /var/www/html/wordpress
sudo chmod -R 755 /var/www/html/wordpress

# Etiquetar el directorio para permitir lectura/escritura (creación de wp-config.php y subida de medios)
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html/wordpress(/.*)?"
sudo restorecon -Rv /var/www/html/wordpress

# Permitir que PHP/Nginx se conecte a la base de datos MariaDB
sudo setsebool -P httpd_can_network_connect_db 1
```

#### Detalle de comandos de seguridad:
* **`chown -R nginx:nginx`**: Transfiere la propiedad recursiva de la carpeta de WordPress al usuario del servidor web.
* **`httpd_sys_rw_content_t`**: Contexto de SELinux que autoriza a Nginx y PHP-FPM a crear `wp-config.php`, instalar plugins y subir imágenes en `wp-content/uploads`.
* **`httpd_can_network_connect_db 1`**: Booleano persistente (`-P`) que habilita la comunicación entre PHP-FPM y MariaDB.

> **Verificación:** Ejecuta `ls -Zd /var/www/html/wordpress` para confirmar la etiqueta `httpd_sys_rw_content_t`, y `getsebool httpd_can_network_connect_db` para confirmar que está en `on`.

---

## 5. Completar la Instalación de WordPress desde el Navegador

1. **Abrir el asistente web:**
   Ingresa en el navegador web de tu equipo cliente o anfitrión:
   ```text
   [http://192.168.100.146:8080](http://192.168.100.146:8080)
   ```
   *(O mediante tu dominio configurado: `http://nexora.local:8080`).*

2. **Seleccionar idioma:**
   Elige **Español** y haz clic en **¡Vamos allá!**.

3. **Ingresar credenciales de MariaDB:**
   Completa el formulario con los datos creados en el Paso 3:
   * **Nombre de la base de datos:** `wordpress`
   * **Nombre de usuario:** `usuario_wp`
   * **Contraseña:** `ContraseñaSegura123!`
   * **Servidor de la base de datos:** `localhost`
   * **Prefijo de tabla:** `wp_`

4. **Generación de `wp-config.php`:**
   * Gracias a los permisos aplicados en el Paso 4, WordPress generará el archivo `wp-config.php` automáticamente y mostrará el botón **Ejecutar la instalación**.
   * *Respaldo manual:* Si por algún motivo el navegador muestra el código PHP en pantalla indicando que no pudo escribir el archivo, créalo desde la terminal:
     ```bash
     cd /var/www/html/wordpress
     sudo vi wp-config.php
     # Pegar el código PHP, presionar Esc, escribir :wq! y Enter
     sudo chown nginx:nginx /var/www/html/wordpress/wp-config.php
     ```

5. **Finalizar configuración del sitio:**
   Define el **Título del sitio**, el **Usuario administrador**, su **Contraseña** y un **Correo electrónico**, y haz clic en **Instalar WordPress**. Una vez completado, podrás iniciar sesión en el panel administrativo (`/wp-admin`).
