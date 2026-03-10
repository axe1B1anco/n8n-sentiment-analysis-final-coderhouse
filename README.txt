Sistema de Análisis de Satisfacción de Clientes con IA
Este proyecto implementa un workflow en n8n que analiza automáticamente respuestas de encuestas de satisfacción de clientes utilizando modelos de lenguaje.
El sistema detecta clientes insatisfechos y genera automáticamente un análisis del comentario junto con una sugerencia de respuesta para el equipo de atención al cliente.
________________________________________
Requisitos
•	n8n instalado
•	cuenta de Google Sheets
•	API Key de Groq
•	cuenta de Gmail para envío de correos
________________________________________
Cómo importar el workflow
1.	Abrir n8n
2.	Ir a "Import Workflow"
3.	Importar el archivo workflow.json
________________________________________
Configuración necesaria
Se deben configurar las siguientes credenciales en n8n:
•	Google Sheets (para leer las respuestas del formulario)
•	Groq API (para ejecutar los modelos de lenguaje)
•	Gmail (para enviar las notificaciones por correo)
Por motivos de seguridad no se incluyen credenciales reales en este repositorio.
________________________________________
Ejecución de pruebas
1.	Agregar una nueva respuesta en el Google Sheet conectado al workflow.
2.	Esperar la ejecución automática del flujo (aprox. 1 minuto).
3.	Si el comentario es negativo, el sistema enviará un correo de alerta con el análisis generado por IA.
________________________________________
Resultado esperado
•	Clasificación automática del comentario
•	Generación de resumen del problema
•	Identificación del motivo de la insatisfacción
•	Sugerencia de respuesta al cliente
•	Notificación automática por correo
