# Configuración de Credenciales

Este documento explica cómo configurar todas las credenciales necesarias para ejecutar el flujo de trabajo.

## ⚠️ Advertencia de Seguridad

**NUNCA** hagas commit de credenciales reales en el repositorio. El archivo `LUMA_workflow_mejorado_sanitized.json` usa placeholders y debe mantenerse así en el control de versiones.

Las credenciales reales deben:
- Configurarse localmente en tu instancia de n8n
- Almacenarse en un .env o archivo de configuración local (NO en git)
- Protegerse con acceso restringido

## Credenciales Requeridas

### 1. Gmail API (OAuth2)

**Propósito**: Leer correos entrantes y enviar respuestas automáticas

**Pasos de configuración**:

1. Ir a [Google Cloud Console](https://console.cloud.google.com)
2. Crear nuevo proyecto o seleccionar uno existente
3. Habilitar las APIs:
   - Gmail API
   - Google Drive API
   - Google Sheets API
   - Google Calendar API
4. Crear credenciales OAuth2 (Aplicación de escritorio)
5. Descargar JSON de credenciales
6. En n8n, crear nueva credencial "Gmail" con el archivo JSON

**Permisos necesarios**:
- gmail.send
- gmail.labels
- gmail.readonly
- drive.file
- sheets.spreadsheets
- calendar.events

### 2. OpenAI API

**Propósito**: Clasificación de emails y generación de resúmenes con GPT-4o-mini

**Pasos de configuración**:

1. Crear cuenta en [OpenAI Platform](https://platform.openai.com)
2. Ir a "API keys" → "Create new secret key"
3. Copiar la clave (solo aparece una vez)
4. En n8n, crear nueva credencial "OpenAI" y pegar la API key

**Modelo usado**: `gpt-4o-mini`

**Límites recomendados**: Configurar cuotas en OpenAI para evitar gastos inesperados

### 3. Google Drive API

**Propósito**: Almacenamiento de CVs y documentos

**Pasos de configuración**:

1. Ya debe estar habilitada si configuraste Gmail OAuth2
2. En n8n, usar misma credencial de Gmail para Drive
3. Crear carpeta en Google Drive para almacenar CVs:
   - Nombre: "LUMA - CVs"
   - Compartida con: cuenta de servicio (si aplica)

**Permisos necesarios**:
- drive.file (ver, crear, modificar archivos)

### 4. Google Sheets API

**Propósito**: Base de datos para candidatos y leads

**Pasos de configuración**:

1. Ya debe estar habilitada si configuraste Gmail OAuth2
2. Crear Google Sheet para candidatos:
   - Nombre: "LUMA - Candidatos"
   - Columnas: Nombre, Email, Teléfono, Experiencia, Fecha Aplicación, Estado, CV URL
3. Crear Google Sheet para leads:
   - Nombre: "LUMA - Leads"
   - Columnas: Empresa, Contacto, Email, Servicio Requerido, Presupuesto, Fecha Consulta, Estado, Follow-up

4. Compartir sheets con la cuenta usada para OAuth2

**Permisos necesarios**:
- sheets.spreadsheets.readonly
- sheets.spreadsheets (para escritura)

### 5. Google Calendar API

**Propósito**: Programación automática de entrevistas y reuniones

**Pasos de configuración**:

1. Ya debe estar habilitada si configuraste Gmail OAuth2
2. En Google Calendar, crear calendario separado:
   - Nombre: "LUMA - Entrevistas"
   - Descripción: "Entrevistas y reuniones automatizadas"
3. Compartir enlace con permisos de edición

**Permisos necesarios**:
- calendar.events (crear, modificar eventos)

### 6. Qdrant Vector Database

**Propósito**: Búsqueda semántica y almacenamiento de embeddings

**Pasos de configuración**:

#### Opción A: Qdrant Cloud (Recomendado)
1. Crear cuenta en [Qdrant Cloud](https://cloud.qdrant.io)
2. Crear nuevo cluster
3. Copiar URL del endpoint (formato: `https://xxxxx-xxxxx.qdrant.io:6333`)
4. Generar API key
5. En n8n, crear credencial "Qdrant" con:
   - URL: `{{QDRANT_ENDPOINT}}`
   - API Key: [tu key]

#### Opción B: Auto-hospedado
1. Desplegar Qdrant localmente:
   ```bash
   docker run -p 6333:6333 qdrant/qdrant
   ```
2. URL: `http://localhost:6333`

**Colecciones necesarias**:
- `proyectos_similares` - para búsqueda de proyectos previos
- `candidatos_cv` - para búsqueda de CVs similares

### 7. OpenAI Embeddings

**Propósito**: Generar embeddings para búsqueda vectorial

**Pasos de configuración**:

1. Usar misma API key de OpenAI
2. Modelo: `text-embedding-3-small`
3. Configurado automáticamente en el nodo "Embeddings OpenAI"

## Configuración en n8n

### Método 1: Interfaz Web de n8n

1. Abrir n8n
2. Ir a Settings → Credentials
3. Hacer clic en "New Credential"
4. Para cada credencial:
   - Seleccionar tipo
   - Ingresar valores
   - Test connection
   - Save

### Método 2: Variables de Entorno (n8n Auto-hospedado)

```bash
# .env file
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=contraseña_segura

# Credenciales
GMAIL_OAUTH_REFRESH_TOKEN=xxx
OPENAI_API_KEY=sk-xxx
QDRANT_API_KEY=xxx
```

## Reemplazar Placeholders

Después de configurar credenciales en n8n:

1. Abrir `LUMA_workflow_mejorado_sanitized.json` en editor de texto
2. Buscar y reemplazar:
   - `{{RH_EMAIL}}` → tu email de RRHH (ej: rh@tuempresa.com)
   - `{{COMPANY_EMAIL}}` → email de contacto (ej: info@tuempresa.com)
   - `{{QDRANT_ENDPOINT}}` → URL de Qdrant (ej: https://xxxxx.qdrant.io:6333)
   - `{{COMPANY_NAME}}` → nombre de tu empresa (ej: Mi Empresa)

3. Importar el archivo modificado en n8n
4. Verificar que todas las credenciales están correctamente vinculadas

## Testing de Credenciales

Una vez configuradas, verificar cada una:

### Gmail
```
Ir a n8n → Node "Gmail Trigger" → Test
Verificar que conecta correctamente a bandeja de entrada
```

### OpenAI
```
Ir a n8n → Node "Email Classifier" → Test
Debería clasificar correctamente un email de ejemplo
```

### Google Drive
```
Ir a n8n → Node con Google Drive → Test
Debería listar archivos de la carpeta configurada
```

### Google Sheets
```
Ir a n8n → Node "Write to Sheets" → Test
Debería escribir fila de prueba
```

### Google Calendar
```
Ir a n8n → Node "Create Calendar Event" → Test
Debería crear evento de prueba
```

### Qdrant
```
Ir a n8n → Node "Upsert in Qdrant" → Test
Debería conectar al cluster exitosamente
```

## Errores Comunes

### "Permission denied" en Gmail
- **Causa**: OAuth2 no tiene permisos correctos
- **Solución**: Re-autorizar con scopes completos

### "Invalid API key" en OpenAI
- **Causa**: API key expirada o incorrecta
- **Solución**: Regenerar key en OpenAI Platform

### "Connection refused" en Qdrant
- **Causa**: Endpoint incorrecto o servicio caído
- **Solución**: Verificar URL y estado del cluster

### "Not found" en Google Sheets
- **Causa**: Sheet ID incorrecto o no compartido
- **Solución**: Verificar ID en URL y permisos de compartición

## Rotación de Credenciales

Implementar rotación regular:

1. **Cada 90 días**: Regenerar API keys de OpenAI
2. **Cada 180 días**: Reautorizar OAuth2 de Google
3. **Cada 30 días**: Rotar Qdrant API key en producción

## Referencias

- [Google Cloud Credentials](https://cloud.google.com/docs/authentication)
- [OpenAI API Docs](https://platform.openai.com/docs/api-reference)
- [Qdrant Documentation](https://qdrant.tech/documentation/)
- [n8n Credentials](https://docs.n8n.io/credentials/)
