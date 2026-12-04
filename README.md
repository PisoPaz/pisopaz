# PisoPaz

Aplicación web para la gestión de viviendas compartidas.

Este documento explica cómo preparar el entorno de desarrollo de PisoPaz
en un ordenador nuevo.

## 1. Tecnologías

El proyecto utiliza:

-   **Laravel 13**
-   **PHP 8.4**
-   **Laravel Sail** para ejecutar Laravel mediante Docker
-   **MySQL 8.4**
-   **Inertia.js 3**
-   **Svelte 5**
-   **Tailwind CSS 4**
-   **Vite**
-   **Composer** y **npm**

El frontend y el backend están en el mismo repositorio. No hay que
levantar un servidor frontend y otro backend por separado.

## 2. Requisitos previos

Instala estas herramientas:

-   Git
-   Docker Engine o Docker Desktop
-   Docker Compose (incluido como `docker compose` en las instalaciones
    actuales de Docker)
-   PHP 8.4 y Composer
-   Node.js y npm

Versiones utilizadas durante la preparación del proyecto:

  Herramienta        Versión comprobada
  ---------------- --------------------
  PHP                               8.4
  Node.js                            22
  npm                                10
  Docker                             29
  Docker Compose                      5

Comprueba que están disponibles:

``` bash
git --version
docker --version
docker compose version
php -v
composer --version
node -v
npm -v
```

Asegúrate también de que Docker está iniciado y de que tu usuario tiene
permiso para ejecutar `docker`.

> **Nota:** Composer se utiliza para instalar las dependencias PHP y
> disponer del ejecutable `vendor/bin/sail`. Node.js y npm se utilizan
> para instalar y compilar los recursos del frontend.

## 3. Descargar el proyecto

Clona el repositorio Git:

``` bash
git clone URL_DEL_REPOSITORIO
```

Entra en la carpeta del proyecto:

``` bash
cd pisopaz
```

Sustituye `URL_DEL_REPOSITORIO` por la dirección Git que facilite el
equipo.

## 4. Instalar dependencias

Instala las dependencias de PHP:

``` bash
composer install
```

Instala las dependencias de JavaScript:

``` bash
npm ci
```

`npm ci` utiliza el archivo `package-lock.json` para instalar las
versiones bloqueadas por el proyecto. Si ese archivo no está versionado
en el repositorio, el equipo debe generarlo y añadirlo antes de usar
este procedimiento.

## 5. Configurar el archivo de entorno

Crea el archivo `.env` a partir de la plantilla:

``` bash
cp .env.example .env
```

Abre `.env` y comprueba que contiene estos valores:

``` dotenv
APP_NAME=PisoPaz
APP_URL=http://localhost
APP_SERVICE=pisopaz-app

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=pisopaz
DB_USERNAME=sail
DB_PASSWORD=password

WWWUSER=1000
WWWGROUP=1000
```

Si el archivo ya contiene estas variables, modifica sus valores en lugar
de duplicarlas. Conserva el resto de variables que trae `.env.example`.

Los valores `WWWUSER` y `WWWGROUP` deben corresponder al usuario y grupo
del trabajador en Linux. Se pueden obtener con:

``` bash
id -u
id -g
```

En Linux, sustituye `1000` por los números que devuelvan esos comandos
si son distintos. En otros sistemas, conserva los valores que requiera
la configuración de Sail.

**Importante:**

-   `DB_HOST=mysql` debe coincidir con el nombre del servicio MySQL de
    `compose.yaml`.
-   `APP_SERVICE=pisopaz-app` debe coincidir con el nombre del servicio
    Laravel en `compose.yaml`.
-   No compartas el archivo `.env`: contiene claves y credenciales
    locales.
-   No sobrescribas `.env` si ya tienes una configuración local que
    quieras conservar.

## 6. Levantar los contenedores

Desde la raíz del proyecto, ejecuta:

``` bash
./vendor/bin/sail up -d --build
```

Esto construye y arranca los servicios definidos en `compose.yaml`.

Comprueba su estado:

``` bash
docker compose ps
```

El servicio `mysql` debe aparecer como `healthy` y `pisopaz-app` debe
estar iniciado.

Si quieres consultar los registros:

``` bash
docker compose logs -f
```

Para salir de la visualización de registros, pulsa `Ctrl + C`. Esto no
detiene los contenedores.

## 7. Preparar Laravel

Genera la clave de la aplicación:

``` bash
./vendor/bin/sail artisan key:generate
```

Ejecuta las migraciones para crear las tablas:

``` bash
./vendor/bin/sail artisan migrate
```

Este comando crea las tablas de la base de datos configurada en `.env`.

> En una instalación nueva, la base de datos se crea a partir de las
> variables `MYSQL_DATABASE`, `MYSQL_USER` y `MYSQL_PASSWORD` definidas
> por el servicio MySQL en `compose.yaml` y `.env`.

## 8. Compilar el frontend

Para generar los archivos CSS y JavaScript que Laravel sirve en el
navegador:

``` bash
npm run build
```

La compilación genera, entre otros archivos:

``` text
public/build/manifest.json
```

Este manifiesto es necesario para que Laravel encuentre los recursos
compilados cuando Vite no está ejecutándose en modo desarrollo.

## 9. Abrir PisoPaz

Abre en el navegador:

<http://localhost>

Si todo está correctamente configurado, Laravel responderá y mostrará la
aplicación.

También puedes comprobar la respuesta desde la terminal:

``` bash
curl -I http://localhost
```

Una respuesta `HTTP/1.1 200 OK` indica que la página está respondiendo
correctamente. También puede haber redirecciones HTTP legítimas según la
ruta.

## 10. Trabajar en modo desarrollo

Mantén los contenedores levantados:

``` bash
./vendor/bin/sail up -d
```

En otra terminal, desde la raíz del proyecto, inicia Vite:

``` bash
npm run dev
```

Deja ese proceso ejecutándose mientras desarrollas para que Vite sirva
los recursos y actualice los cambios del frontend.

Cuando termines, detén Vite con `Ctrl + C`.

Para detener los contenedores:

``` bash
./vendor/bin/sail down
```

Este comando detiene y elimina los contenedores del proyecto, pero **no
elimina el volumen de datos de MySQL**.

Para volver a trabajar otro día:

``` bash
./vendor/bin/sail up -d
npm run dev
```

## 11. Comandos útiles

  --------------------------------------------------------------------------------
  Acción                              Comando
  ----------------------------------- --------------------------------------------
  Arrancar servicios                  `./vendor/bin/sail up -d`

  Arrancar y reconstruir              `./vendor/bin/sail up -d --build`

  Detener servicios                   `./vendor/bin/sail down`

  Ver contenedores                    `docker compose ps`

  Ver registros                       `docker compose logs -f`

  Ejecutar migraciones                `./vendor/bin/sail artisan migrate`

  Consultar versión Laravel           `./vendor/bin/sail artisan --version`

  Limpiar cachés de Laravel           `./vendor/bin/sail artisan optimize:clear`

  Compilar frontend                   `npm run build`

  Servir frontend en desarrollo       `npm run dev`
  --------------------------------------------------------------------------------

También se pueden ejecutar comandos Artisan mediante Sail:

``` bash
./vendor/bin/sail artisan COMANDO
```

## 12. Solución de problemas frecuentes

### Error: `Vite manifest not found`

Laravel no encuentra `public/build/manifest.json`.

Solución:

``` bash
npm ci
npm run build
```

### Error: no se puede resolver el host `mysql`

Comprueba que:

1.  Los dos servicios están iniciados.
2.  `DB_HOST=mysql` está configurado en `.env`.
3.  `APP_SERVICE=pisopaz-app` coincide con el servicio Laravel de
    `compose.yaml`.
4.  Ambos contenedores están conectados a la red Docker del proyecto.

Consulta su estado:

``` bash
docker compose ps
```

Consulta los registros:

``` bash
docker compose logs mysql
docker compose logs pisopaz-app
```

### El puerto 80 está ocupado

Si otro programa o contenedor utiliza el puerto 80, cambia o añade en
`.env`:

``` dotenv
APP_PORT=8080
```

Recrea los servicios:

``` bash
./vendor/bin/sail down
./vendor/bin/sail up -d
```

En ese caso, abre <http://localhost:8080>.

### Cambios de configuración que no se reflejan

Limpia las cachés de Laravel:

``` bash
./vendor/bin/sail artisan optimize:clear
```

Si has cambiado dependencias de JavaScript, vuelve a instalarlas:

``` bash
npm ci
```

Y compila de nuevo si vas a probar la versión compilada:

``` bash
npm run build
```

## 13. Datos y seguridad

-   El volumen Docker de MySQL conserva la base de datos cuando se
    ejecuta `sail down`.
-   **No ejecutes `docker compose down -v` salvo que quieras borrar
    también los volúmenes y los datos locales de la base de datos.**
-   No subas `.env` al repositorio.
-   No compartas contraseñas, claves de aplicación ni datos reales de
    usuarios.
-   Cada trabajador debe utilizar su propio `.env` local.
-   Antes de actualizar dependencias, revisa los cambios del repositorio
    y sigue las indicaciones del equipo.

------------------------------------------------------------------------

## Resumen rápido de instalación

Una vez instalados los requisitos y clonado el repositorio, los comandos
principales son:

``` bash
cd pisopaz

composer install
npm ci

cp .env.example .env
# Editar .env y configurar APP_SERVICE, DB_* y WWWUSER/WWWGROUP.

./vendor/bin/sail up -d --build

./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate

npm run build
```

Después, abre <http://localhost>.

Para desarrollar con recarga de frontend, ejecuta también:

``` bash
npm run dev
```
