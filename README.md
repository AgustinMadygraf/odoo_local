# Odoo Local - Docker Compose Setup

Este proyecto permite levantar una instancia local de Odoo 18 junto con una base de datos PostgreSQL 16 usando Docker Compose.

## Requisitos previos

- [Docker](https://www.docker.com/get-started) instalado
- [Docker Compose](https://docs.docker.com/compose/install/) instalado

## Estructura del proyecto

- `docker-compose.yml`: Archivo principal de configuración de los servicios Docker.
- `addons/`: Carpeta para tus módulos personalizados de Odoo (se crea automáticamente si no existe).
- `send_form.py`: Script que envía la URL pública generada por ngrok a un formulario externo.
- `.env`: Archivo con variables de entorno (necesario para ngrok y sendform).

## Instalación y puesta en marcha

1. **Clona o descarga este repositorio en tu máquina local.**

2. **Configura las variables de entorno:**

   Copia el archivo `.env.example` a `.env` y configura las variables necesarias:
   
   ```
   NGROK_AUTHTOKEN=tu_token_ngrok_aqui
   NGROK_PORT=8069
   FORM_URL=https://tu_dominio.com/odoo/form.php
   FORM_USER=tu_usuario
   FORM_PASS=tu_contraseña
   ```

3. **Levanta los servicios con Docker Compose:**

   ```powershell
   docker compose up -d
   ```

   Esto descargará las imágenes necesarias y levantará los contenedores de Odoo, PostgreSQL, ngrok y sendform.

4. **Accede a Odoo:**

   Abre tu navegador y ve a [http://localhost:8069](http://localhost:8069)

5. **Credenciales por defecto de la base de datos:**

   - Usuario: `odoo`
   - Contraseña: `odoo`
   - Host: `db`
   - Base de datos: `postgres`


## Comandos útiles

- **Iniciar todos los servicios (Odoo, PostgreSQL, ngrok y sendform):**
   ```powershell
   docker compose up -d
   ```

- **Ver logs:**
   ```powershell
   docker compose logs -f
   ```

- **Ver logs específicos del servicio sendform:**
   ```powershell
   docker compose logs -f sendform
   ```

- **Detener todos los servicios:**
   ```powershell
   docker compose down
   ```

- **Iniciar solo Odoo y ngrok:**
   ```powershell
   docker compose up -d odoo ngrok
   ```

- **Ejecutar manualmente el servicio sendform:**
   ```powershell
   docker compose up sendform
   ```

## Descripción de los servicios

### Odoo y PostgreSQL
El núcleo de la aplicación con la base de datos correspondiente.

### ngrok
Crea un túnel seguro para hacer accesible tu instancia local de Odoo desde Internet.

### sendform
Servicio que automáticamente:
1. Detecta la URL pública generada por ngrok
2. Envía esta URL al formulario externo definido en FORM_URL
3. Autentica la solicitud usando las credenciales en FORM_USER y FORM_PASS

## Notas

- Los datos de la base de datos y de Odoo se almacenan en volúmenes Docker para persistencia.
- Puedes agregar tus módulos personalizados en la carpeta `addons`.
- Para que el servicio sendform funcione correctamente, ngrok debe estar en ejecución.

---

Si tienes dudas o problemas, revisa la documentación oficial de [Odoo](https://www.odoo.com/documentation/) y [Docker Compose](https://docs.docker.com/compose/).
