# 🗳️ Registraduría Web

Aplicación web diseñada para consultar la mesa de votación de forma rápida y eficiente, junto con un sistema de administración que permite gestionar la información mediante operaciones CRUD.

---

## 📌 Descripción del proyecto

Esta aplicación fue desarrollada utilizando PostgreSQL como base de datos principal, debido a su alto rendimiento, soporte de múltiples tipos de datos y capacidad para manejar grandes volúmenes de información sin afectar la estabilidad del sistema.

El sistema permite a los ciudadanos consultar su lugar de votación, mientras que los administradores pueden gestionar ciudadanos, documentos, mesas y zonas desde un panel de control.

---

## ⚙️ Instalación y configuración

Para ejecutar el proyecto correctamente, sigue estos pasos:

1. Clona el repositorio en tu equipo.
2. Accede a PostgreSQL y crea una base de datos llamada:

   registraduriaD

3. Importa las tablas proporcionadas en la guía del proyecto.
4. Configura las credenciales de conexión en el archivo `db.properties`.
5. Configura el servidor Apache Tomcat:
   - Asegúrate de que el proyecto se despliegue como **WAR exploded**
   - Define como ruta inicial:  
     `/InicioServlet`
6. Inicia el servidor y ejecuta la aplicación.

---

## 🚀 Funcionalidades principales

### 🔍 Consulta de mesa de votación

Desde la página principal, el usuario puede acceder a la opción de consulta ingresando su documento. El sistema valida el estado del documento y muestra:

- Documento **vigente** → información de la mesa de votación  
- Documento **vencido, cancelado o inexistente** → mensaje correspondiente  
- Datos incompletos → notificación de información no disponible  

---

### 🔐 Panel de administración

A través del login, los administradores pueden ingresar usando credenciales almacenadas en la base de datos.

Una vez autenticados, acceden a un dashboard con las siguientes opciones:

#### 👤 Ciudadanos
- Registrar nuevos ciudadanos  
- Buscar por documento  
- Editar información  
- Eliminar registros (no recomendado en entornos reales)

#### 🪪 Documentos
- Registrar documentos expedidos  
- Cambiar estado del documento (vigente, vencido, etc.)  
- Eliminar registros  

#### 🗳️ Mesas
- Crear y editar mesas  
- Asociarlas a zonas sin necesidad de ingresar IDs manualmente  

#### 🌍 Zonas
- Gestión de zonas y ciudades  
- Relación directa con mesas  

#### 🔄 Cambio de base de datos
El sistema incluye soporte para múltiples bases de datos.  
Si no se configuran correctamente, el sistema evita errores críticos y mantiene la estabilidad sin romper la aplicación.

---

## 🧠 Características técnicas

- Arquitectura basada en patrón DAO  
- Soporte para múltiples motores de base de datos  
- Validaciones en backend  
- Manejo de errores sin interrupción del sistema  
- Interfaz funcional orientada a usabilidad  

---

## 📌 Notas finales

Este proyecto representa una solución funcional para la gestión y consulta de información electoral a nivel básico. Está diseñado con enfoque educativo, pero puede escalarse con mejoras en seguridad, validación de datos y optimización del sistema.

💡 Se aceptan sugerencias y mejoras para futuras versiones.
