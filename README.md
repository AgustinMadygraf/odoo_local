# Odoo Local - Docker Compose Setup

Este proyecto permite levantar una instancia local de Odoo 18 junto con una base de datos PostgreSQL 16 usando Docker Compose.

## Requisitos previos

- [Docker](https://www.docker.com/get-started) instalado
- [Docker Compose](https://docs.docker.com/compose/install/) instalado

## Estructura del proyecto

- `docker-compose.yml`: Archivo principal de configuración de los servicios Docker.
- `addons/`: Carpeta para tus módulos personalizados de Odoo (se crea automáticamente si no existe).

## Instalación y puesta en marcha

1. **Clona o descarga este repositorio en tu máquina local.**

2. **Levanta los servicios con Docker Compose:**

   ```powershell
   docker compose up -d
   ```

   Esto descargará las imágenes necesarias y levantará los contenedores de Odoo y PostgreSQL.

3. **Accede a Odoo:**

   Abre tu navegador y ve a [http://localhost:8069](http://localhost:8069)

4. **Credenciales por defecto de la base de datos:**

   - Usuario: `odoo`
   - Contraseña: `odoo`
   - Host: `db`
   - Base de datos: `postgres`


## Comandos útiles

- **Iniciar todos los servicios (Odoo y PostgreSQL):**
   ```powershell
   docker compose up -d
   ```

- **Ver logs:**
   ```powershell
   docker compose logs -f
   ```

- **Detener todos los servicios:**
   ```powershell
   docker compose down
   ```

## Descripción de los servicios

### Odoo y PostgreSQL
El núcleo de la aplicación con la base de datos correspondiente.

## Notas

- Los datos de la base de datos y de Odoo se almacenan en volúmenes Docker para persistencia.
- Puedes agregar tus módulos personalizados en la carpeta `addons`.

---

Si tienes dudas o problemas, revisa la documentación oficial de [Odoo](https://www.odoo.com/documentation/) y [Docker Compose](https://docs.docker.com/compose/).
