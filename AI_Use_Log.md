## AI Use Log
Se utilizo IA para la mayoría de imágenes, se tranformaron fotos a dibujo. También se utilizó para crear la estructura de botones e iconos del figma, después se acomodaron botones títulos etc., pero el contenido fue todo creado por nosotros.

## ===ESTE ES SOLO UN EJEMPLO===

# Registro de Uso de IA (AI Use Log)

Este documento registra el uso de herramientas de inteligencia artificial generativa durante el desarrollo de este proyecto, asegurando la transparencia, trazabilidad y calidad del código.

## Resumen de Herramientas Utilizadas
* **Gemini / ChatGPT:** Arquitectura de software, generación de código boilerplate y redacción de documentación.
* **GitHub Copilot:** Autocompletado en tiempo real y generación de pruebas unitarias.

---

## Registro de Interacciones

### [2026-12-22] - Configuración de autenticación JWT
* **Herramienta:** Gemini
* **Módulo / Archivo afectado:** `src/middleware/auth.js`
* **Propósito:** Generar la estructura base para validar tokens JWT y manejar errores de expiración.
* **Prompt / Instrucción clave:** *"Crea un middleware en Express para validar tokens JWT usando jsonwebtoken, manejando tokens expirados e inválidos con códigos HTTP adecuados."*
* **Modificaciones y Validación:** 
  * Se ajustaron los mensajes de error para que coincidieran con el estándar de la API.
  * Se verificó manualmente que la clave secreta se leyera desde variables de entorno (`process.env.JWT_SECRET`).
  * Se probaron todos los casos borde usando Postman y pruebas unitarias.

### [2026-12-20] - Optimización de consulta SQL
* **Herramienta:** ChatGPT
* **Módulo / Archivo afectado:** `src/repositories/reportRepository.js`
* **Propósito:** Reducir el tiempo de ejecución de una consulta con múltiples `JOIN`.
* **Prompt / Instrucción clave:** *"Optimiza esta consulta PostgreSQL para obtener ventas mensuales por categoría sin usar subconsultas correlacionadas."*
* **Modificaciones y Validación:** 
  * Se reemplazó la subconsulta por un CTE (`WITH`).
  * Se ejecutó `EXPLAIN ANALYZE` en la base de datos de desarrollo confirmando una mejora del 40% en el tiempo de respuesta.

### [2026-12-18] - Redacción del README
* **Herramienta:** Gemini
* **Módulo / Archivo afectado:** `README.md`
* **Propósito:** Estructurar la guía de instalación y uso inicial del repositorio.
* **Prompt / Instrucción clave:** *"Redacta una sección de 'Primeros pasos' clara y concisa para un proyecto en Node.js con Docker."*
* **Modificaciones y Validación:** Revisado y editado manualmente para asegurar que los comandos coincidieran con el `docker-compose.yml` real.

---

## Políticas del Proyecto sobre IA
1. **Revisión humana obligatoria:** Todo código generado por IA debe ser entendido, probado y aprobado por un desarrollador antes de hacer *merge* a `main`.
2. **Privacidad:** No se comparten credenciales, llaves privadas ni datos sensibles de clientes en los *prompts*.
