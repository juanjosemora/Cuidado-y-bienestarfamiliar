# Cuidado-y-bienestarfamiliar

Bienestar Familiar - API Django
Descripción

Proyecto Django que implementa una API para la gestión de información de familias, citas y reportes, con endpoints de prueba, documentación Swagger y health check.

El proyecto incluye:

Endpoints básicos funcionales para familias, citas y reportes.

Documentación de la API con Swagger.

Endpoint de health check (/health/).

Home con mensaje de bienvenida (/).

Este proyecto puede servir como base para implementar funcionalidades adicionales de un sistema de gestión familiar o social.

Tecnologías

Python 3.14

Django 6.0

Django REST Framework

drf-yasg (Swagger)

CORSheaders

Instalación

Clonar el repositorio:

git clone <URL_DEL_REPOSITORIO>
cd bienestar-familiar


Crear entorno virtual:

python -m venv venv


Activar el entorno virtual:

Windows:

venv\Scripts\activate


Linux/macOS:

source venv/bin/activate


Instalar dependencias:

pip install -r requirements.txt


Migrar la base de datos:

py manage.py migrate


Correr el servidor de desarrollo:

py manage.py runserver

Estructura del proyecto
bienestar-familiar/
├─ core/                  # Endpoints de Swagger y Health
├─ familias/              # App familias
├─ citas/                 # App citas
├─ reportes/              # App reportes
├─ config/                # Configuración de Django
├─ manage.py
├─ requirements.txt
└─ venv/

Endpoints
Endpoint	Método	Descripción
/	GET	Home - mensaje de bienvenida
/swagger/	GET	Documentación Swagger de la API
/health/	GET	Health check, devuelve {"status":"ok"}
/familias/	GET	Lista de familias (vacío por defecto)
/citas/	GET	Lista de citas (vacío por defecto)
/reportes/	GET	Lista de reportes (vacío por defecto)

Nota: /swagger/ muestra todos los endpoints disponibles y su documentación.

Cómo probar la API
Opción 1: Navegador

Para endpoints GET:

http://127.0.0.1:8000/
http://127.0.0.1:8000/health/
http://127.0.0.1:8000/familias/
http://127.0.0.1:8000/citas/
http://127.0.0.1:8000/reportes/

Opción 2: Postman

Instala Postman: https://www.postman.com/downloads/

Crear nueva request → seleccionar método GET

Escribir la URL local (http://127.0.0.1:8000/familias/)

Click en Send → revisar respuesta JSON

Opción 3: Hoppscotch (GET solo)

Abrir https://hoppscotch.io/

Seleccionar GET → escribir URL → Send

Notas

Este proyecto está en modo desarrollo, no se recomienda usarlo en producción.

Para producción, configurar WSGI/ASGI, base de datos segura y servidores como Gunicorn/Nginx.

Las apps familias, citas y reportes contienen vistas de ejemplo y pueden ampliarse según las necesidades del proyecto.
