# Guía de Seguridad

Este documento describe prácticas de seguridad críticas para proteger las credenciales y datos en este flujo de trabajo.

## ⚠️ ADVERTENCIAS CRÍTICAS

### 1. NUNCA Commitear Credenciales

```bash
# ❌ INCORRECTO - Expondrá credenciales
git add LUMA_workflow_mejorado.json
git commit -m "Update workflow"
git push

# ✅ CORRECTO - Usar archivo sanitizado
git add LUMA_workflow_mejorado_sanitized.json
git commit -m "Update workflow"
git push
```

El archivo original (`LUMA_workflow_mejorado.json`) contiene:
- Email addresses reales
- URLs de servicios
- Referencias de credenciales internas

**Mantenlo LOCAL SOLO**. Usa `.gitignore` para prevenir commits accidentales.

### 2. Proteger el .env

Si usas archivo `.env` para variables de entorno:

```bash
# En terminal
chmod 600 .env
git add .gitignore
# Asegúrate de que .env está en .gitignore
```

**Nunca**:
- Compartir archivo `.env` por email, Slack, o cualquier medio
- Subir a repositorio (público o privado)
- Dejar en servidores de desarrollo sin protección

### 3. Credenciales Compartidas

Si el proyecto se comparte con otros:

1. **Crear cuenta de servicio separada**:
   ```
   Email: luma-automatizacion@tu-dominio.com
   Permisos: Solo los necesarios (principio de menor privilegio)
   ```

2. **No compartir credenciales personales**:
   ```
   ❌ MALO:   Usar tu cuenta personal de Google/OpenAI
   ✅ BUENO:  Crear cuenta de servicio específica
   ```

3. **Rotar después de compartir**:
   - Si alguien tuvo acceso a credenciales
   - Regenerar API keys en todos los servicios
   - Re-autorizar OAuth2

## Prácticas de Seguridad Recomendadas

### Almacenamiento Local

```bash
# Crear estructura segura
mkdir -p ~/.luma_secrets
chmod 700 ~/.luma_secrets
cp .env ~/.luma_secrets/.env

# En .gitignore
.env
.env.local
.env.*.local
```

### Acceso a Credenciales en Producción

```bash
# ✅ RECOMENDADO: Usar variables de entorno
export OPENAI_API_KEY="sk-..."
export QDRANT_API_KEY="..."

# ✅ ALTERNATIVA: Usar n8n Credential Manager
# - n8n almacena encriptadas
# - No exponer en archivos
# - Acceso controlado por permisos

# ❌ NO HACER: Hardcodear en JSON
# ❌ NO HACER: Almacenar en archivos de configuración sin protección
```

### En Producción (n8n Alojado)

1. **Usar n8n Cloud o instancia dedicada**
   - Encriptación de credenciales automática
   - Backup encriptado
   - SSL/TLS por defecto

2. **Configurar acceso controlado**
   - Autenticación de dos factores (2FA)
   - LDAP/SSO si es posible
   - Auditoría de accesos

3. **Monitorear uso de APIs**
   ```
   - OpenAI: Dashboard de uso/costos
   - Google: Google Cloud Console logs
   - Qdrant: Dashboard de stats
   ```

### Manejo de Datos Personales

El flujo procesa:
- **Datos de candidatos**: Nombres, emails, CVs (PII)
- **Información de empresas**: Nombres, contactos, requisitos
- **Correspondencia**: Contenido de emails

**Responsabilidades**:

1. **GDPR Compliance** (si operas en EU):
   - Consentimiento explícito para procesar emails
   - Derecho a eliminar (right to be forgotten)
   - Privacidad por defecto

2. **Almacenamiento seguro**:
   - Google Drive: Compartir solo con usuarios autorizados
   - Google Sheets: Acceso restringido
   - Backup encriptado

3. **Retención de datos**:
   - Definir política de eliminación
   - Eliminar CVs rechazados después de X meses
   - Archivar datos antiguos

### Auditoría y Logs

1. **Habilitar logs en n8n**:
   ```
   n8n settings → Logging level: "info"
   Revisar logs regularmente para actividades sospechosas
   ```

2. **Monitorear ejecuciones**:
   ```
   - Verificar tasas de error
   - Alertas en fallos críticos
   - Logs de cambios en workflow
   ```

3. **Google Cloud Audit Logs**:
   ```
   Google Cloud Console → Logs → Activity
   Revisar accesos a Gmail, Drive, Sheets
   ```

## Manejo de Incidentes

### Si sospechas exposición de credenciales:

1. **Inmediatamente**:
   ```bash
   # 1. Rotar todas las credenciales
   # - OpenAI: Regenerar API key
   # - Google: Re-autorizar OAuth2
   # - Qdrant: Regenerar API key
   
   # 2. Revocar accesos
   # Revisar permisos en cada servicio
   ```

2. **En 24 horas**:
   ```
   - Auditar logs de acceso
   - Revisar cambios recientes
   - Contactar a Google/OpenAI si es necesario
   ```

3. **Comunicar a stakeholders**:
   ```
   - Información al equipo
   - Plan de remediación
   - Acciones preventivas
   ```

### Limpieza después de compromiso:

```bash
# En n8n
1. Pausar workflow
2. Regenerar todas las credenciales
3. Revisar código malicioso
4. Reactivar con credenciales nuevas

# En repositorio
1. Audit histórico de git (buscar secrets)
2. Si hay credenciales expuestas:
   - git filter-branch (o tool similar)
   - Regenerar credenciales
   - Notificar a equipo
```

## Revisión de Seguridad

### Checklist mensual:

- [ ] Revisar logs de ejecución
- [ ] Verificar permisos de carpetas Google Drive
- [ ] Comprobar API usage en OpenAI
- [ ] Revisar acceso al repositorio
- [ ] Auditar cambios en workflow
- [ ] Verificar integridad de datos

### Checklist semestral:

- [ ] Rotar API keys (OpenAI, Qdrant)
- [ ] Re-autorizar OAuth2 (Google)
- [ ] Revisar permisos de usuarios n8n
- [ ] Backup completo del workflow
- [ ] Análisis de seguridad del código
- [ ] Actualizar documentación

## Mejoras de Seguridad Futuras

Considerar implementar:

1. **Encriptación de datos**:
   - Encriptar CVs en reposo
   - TLS para todas las conexiones

2. **Rate limiting**:
   - Limitar requests a APIs
   - Prevenir abuse de créditos OpenAI

3. **Webhook validation**:
   - Firmar webhooks
   - Validar origen de requests

4. **Secrets rotation automática**:
   - Tools como HashiCorp Vault
   - Rotación programada de keys

5. **Monitoring y alertas**:
   - Alertas en uso anómalo de APIs
   - Notificaciones de fallos críticos
   - Dashboards de seguridad

## Contacto y Reportar Issues

Si descubres vulnerabilidad de seguridad:

1. **NO publicar en issues públicos**
2. Contactar privadamente al equipo
3. Proporcionar detalles técnicos
4. Permitir tiempo para remediación
5. Coordinar divulgación responsable

## Referencias

- [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [Google Cloud Security Best Practices](https://cloud.google.com/security/best-practices)
- [OpenAI Security](https://platform.openai.com/security)
- [GDPR Compliance](https://gdpr-info.eu/)
- [n8n Security](https://docs.n8n.io/security/)

---

**Última actualización**: 2026-08-25  
**Versión**: 1.0
