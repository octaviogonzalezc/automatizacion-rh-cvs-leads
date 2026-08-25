# Automatización RH - Flujo de Trabajo de CVs y Leads

## Descripción General

Este proyecto es un flujo de trabajo automatizado de n8n diseñado para gestionar y procesar automáticamente dos tipos de solicitudes de correo electrónico:

1. **Solicitudes de Empleo (CVs)**: Procesa candidatos que envían su CV y solicitudes de empleo
2. **Consultas de Proyectos**: Gestiona consultas de empresas interesadas en servicios de automatización

## Características Principales

### Procesamiento Inteligente de Emails
- **Clasificación automática** de correos entrantes usando IA (GPT-4o-mini)
- **Extracción de información** de PDFs adjuntos (CVs, propuestas)
- **Análisis semántico** con embeddings de OpenAI y búsqueda vectorial en Qdrant

### Flujo para Solicitudes de Empleo
- Clasificación de candidatos por nivel de experiencia
- Extracción y procesamiento de CVs en PDF
- Almacenamiento de información de candidatos en Google Sheets
- Programación automática de entrevistas en Google Calendar
- Archivado de CVs en Google Drive

### Flujo para Consultas de Proyectos
- Clasificación de consultas según tipo de servicio
- Extracción de requisitos y presupuesto
- Registro de leads en Google Sheets
- Seguimiento y gestión de propuestas
- Integración con el sistema de calendario para follow-ups

## Tecnologías Utilizadas

- **n8n**: Plataforma de automatización visual
- **Gmail API**: Recepción y envío de correos
- **OpenAI API**: Clasificación de textos y embeddings
- **Qdrant Vector DB**: Base de datos vectorial para búsqueda semántica
- **Google Drive API**: Almacenamiento de documentos
- **Google Sheets API**: Base de datos para candidatos y leads
- **Google Calendar API**: Programación de entrevistas y reuniones

## Estructura del Proyecto

```
LUMA_workflow_mejorado_sanitized.json  - Flujo de trabajo principal (listo para producción)
LUMA_workflow_mejorado.json            - Archivo original de referencia
README.md                               - Este archivo
.gitignore                              - Archivos excluidos del control de versión
CREDENTIALS.md                          - Guía de configuración de credenciales
SECURITY.md                             - Información de seguridad
```

## Configuración Inicial

### Requisitos Previos

1. **Cuenta de n8n** (autohospedado o n8n.cloud)
2. **Credenciales de APIs**:
   - Gmail (OAuth2)
   - OpenAI (API Key)
   - Google Drive (OAuth2)
   - Google Sheets (OAuth2)
   - Google Calendar (OAuth2)
   - Qdrant (URL y API Key)

### Instalación

1. **Descargar el archivo de flujo**:
   ```bash
   git clone <repository-url>
   cd Automatización\ RH_\ CVs\ \&\ Leads
   ```

2. **Importar en n8n**:
   - Abrir n8n
   - Ir a "Workflows" → "Import"
   - Seleccionar `LUMA_workflow_mejorado_sanitized.json`
   - Aceptar importación

3. **Configurar Credenciales** (ver `CREDENTIALS.md`):
   - Reemplazar placeholders `{{PLACEHOLDER}}` con valores reales
   - Configurar cada integración en n8n

4. **Configurar Servicios Externos**:
   - Crear carpeta en Google Drive para almacenamiento de CVs
   - Crear hojas de cálculo en Google Sheets para candidatos y leads
   - Configurar calendario en Google Calendar

## Variables de Configuración

El archivo sanitizado usa placeholders para valores sensibles. Reemplazar con tus valores:

| Placeholder | Descripción | Ejemplo |
|---|---|---|
| `{{RH_EMAIL}}` | Email del departamento de RRHH | rh@tuempresa.com |
| `{{COMPANY_EMAIL}}` | Email general de la empresa | info@tuempresa.com |
| `{{QDRANT_ENDPOINT}}` | URL del servicio Qdrant | https://xxxxx.qdrant.io:6333 |
| `{{COMPANY_NAME}}` | Nombre de la empresa | Tu Empresa S.A.S |

## Flujo de Trabajo Detallado

### 1. Trigger de Gmail
- Escucha nuevos correos en la bandeja de entrada
- Procesa adjuntos (PDFs, documentos)

### 2. Clasificación de Email
- Envía el contenido del email a OpenAI
- Clasifica en: "Job application", "Project inquiry", "Company info request"

### 3. Rama 1: Solicitudes de Empleo
- Extrae información del CV (PDF)
- Genera resumen con IA
- Almacena en Google Sheets
- Envía confirmación al candidato
- Programa entrevista (si aplica)

### 4. Rama 2: Consultas de Proyectos
- Extrae requisitos y presupuesto
- Busca proyectos similares en Qdrant
- Almacena lead en Google Sheets
- Programa follow-up en calendario
- Envía respuesta automática

## Mantenimiento

### Monitoreo
- Revisar logs de n8n regularmente
- Verificar tasa de éxito/error de ejecuciones
- Monitorear usage de APIs

### Actualizaciones
- Mantener APIs actualizadas
- Revisar cambios en APIs de Google/OpenAI
- Actualizar prompts según necesidad

### Backup
- Exportar workflow regularmente
- Guardar configuración de credenciales en lugar seguro
- Backup de Google Sheets con datos

## Soporte y Documentación

- [Documentación de n8n](https://docs.n8n.io)
- [API de Gmail](https://developers.google.com/gmail/api)
- [API de OpenAI](https://platform.openai.com/docs)
- [Documentación de Qdrant](https://qdrant.tech/documentation/)

## Licencia

Este proyecto es propietario. Usar solo con autorización.

## Contacto

Para preguntas sobre implementación o soporte, contactar al equipo de automatización.
