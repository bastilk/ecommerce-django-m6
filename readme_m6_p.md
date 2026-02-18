# Ecommerce Portafolio - Módulo 6
**Autor:** Bastián Alarcón  
**Framework:** Django  
**Proyecto:** Sistema de Autenticación con Vistas Protegidas  
------------------------------------------------------------------------------

## Descripción

Este proyecto corresponde al Módulo 6 del curso de Desarrollo de Aplicaciones Web con Django.

Se implementa un sistema completo de autenticación que incluye:

- Registro de usuarios
- Inicio de sesión
- Cierre de sesión
- Vista protegida
- Navegación dinámica según estado de sesión

El sistema simula un mini e-commerce visual con productos estáticos y panel de usuario protegido.

----------------------------------------------------------------------------------

## Tecnologías utilizadas

- Python 3
- Django
- SQLite (base de datos por defecto)

-----------------------------------------------------------------------------------

## Cómo ejecutar el proyecto

1. Clonar o descargar el repositorio.
2. Ingresar a la carpeta del proyecto.
3. Ejecutar:

python manage.py migrate
python manage.py runserver

4. Abrir en navegador:

http://127.0.0.1:8000/


---------------------------------------------------------------------------

## Funcionalidades implementadas

### Registro de Usuario
- Formulario basado en `UserCreationForm`.
- Validación automática de contraseña.
- Confirmación de contraseña.
- Redirección automática al panel tras registro exitoso.

### Login
- Implementado usando `LoginView`.
- Redirección automática al panel.
- Mensajes de validación.

### Logout
- Implementado usando `LogoutView`.
- Redirección al login tras cerrar sesión.

### Vista Protegida
- Decorador `@login_required`.
- Redirección automática si el usuario no está autenticado.

---------------------------------------------------------------------------------

## Rutas principales

| Ruta | Descripción |
|------|------------|
| / | Página principal |
| /registro/ | Registro de usuario |
| /login/ | Inicio de sesión |
| /panel/ | Vista protegida |

---------------------------------------------------------------------------

## Estructura del Proyecto
ecommerce_m6/
│
├── manage.py
├── ecommerce_m6/
├── usuarios/
└── templates/

----------------------------------------------------------------------------------

## Evidencia solicitada

Se adjuntan capturas de:

- Registro de usuario exitoso
- Inicio de sesión
- Acceso a vista protegida
- Redirección al intentar acceder sin autenticación

--------------------------------------------------------------------------

## Objetivos cumplidos

El proyecto cumple con:

 -Implementación correcta del sistema de autenticación  
 -Uso de Django Forms  
 -Protección de vistas  
 -Template base con herencia  
 -Navegación dinámica  
 -Estructura ordenada  
 -Proyecto ejecutable sin errores  
