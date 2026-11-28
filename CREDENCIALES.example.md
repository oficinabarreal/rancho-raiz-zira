# Credenciales — plantilla (NO subir valores reales a git)

> ⚠️ **Este archivo es una plantilla.** Los valores reales viven en `.env`
> (gitignored) o en los **GitHub Secrets** del repositorio.
> Nunca escribas un token, secret o password en un archivo trackeado.

## Variables de entorno requeridas

| Variable | Dónde se usa | Dónde obtenerla |
| --- | --- | --- |
| `GOOGLE_CLIENT_ID` | `crm/oauth_capture.py` | Google Cloud Console → APIs y servicios → Credenciales |
| `GOOGLE_CLIENT_SECRET` | `crm/oauth_capture.py` | Google Cloud Console → Credenciales → cliente OAuth Web |
| `GOOGLE_API_KEY` | workflows CMS / simulación | Google Cloud Console → Credenciales → API key (Sheets) |
| `CRM_WHATSAPP_TOKEN` | `pipeline/`, workflows | Meta Developers → WhatsApp → Token de acceso |
| `CRM_WHATSAPP_PHONE_ID` | workflows | Meta Developers → WhatsApp → ID de teléfono |
| `CRM_INSTAGRAM_TOKEN` | workflows | Meta Developers → Instagram Graph API |
| `CRM_INSTAGRAM_USER_ID` | workflows | Meta Developers → Instagram Graph API |
| `CRM_KOMMO_TOKEN` | workflows | Kommo → Configuración → API |
| `CRM_KOMMO_SUBDOMAIN` | workflows | Kommo |
| `CRM_TG_TOKEN` | Telegram bot | @BotFather → `/token` |
| `CRM_TG_CHAT_ID` | Telegram bot | @userinfobot |
| `OPENCODE_API_KEY` | `proxy_bigpickle.py`, `test_combinations.sh` | opencode.ai → settings → API keys |
| `CMS_WEBHOOK_URL` | `simulaciones/chats/` | Google Apps Script → Implementar → URL de ejecución |

## Google Cloud

- **Proyecto:** (nombre del proyecto en la consola)
- **APIs habilitadas:** Gmail, Calendar, Drive, Sheets, Maps
- **Redirect URI registrada:** `http://localhost:8080`

### Renovación del token de Google

1. Abrir https://console.cloud.google.com/apis/credentials
2. Seleccionar el cliente OAuth 2.0 Web
3. Verificar que la `redirect_uri` sea `http://localhost:8080`
4. Ejecutar `python crm/oauth_capture.py`
5. Abrir el link generado, autorizar y capturar el código

El token se guarda en `crm_state/.google_token.json` (gitignored) y se auto-refresca.

## Dónde configurar los GitHub Secrets

```
gh secret set CRM_TG_TOKEN --body "..."
gh secret set CRM_TG_CHAT_ID --body "..."
gh secret set GOOGLE_API_KEY --body "..."
gh secret set CRM_WHATSAPP_TOKEN --body "..."
gh secret set CRM_WHATSAPP_PHONE_ID --body "..."
gh secret set CRM_INSTAGRAM_TOKEN --body "..."
gh secret set CRM_INSTAGRAM_USER_ID --body "..."
gh secret set CRM_KOMMO_TOKEN --body "..."
gh secret set CRM_KOMMO_SUBDOMAIN --body "..."
```

## Reglas

- `.env` **nunca** se sube a git (ya está en `.gitignore`).
- `crm_state/` contiene tokens y datos locales (gitignored).
- Si un secret se filtra: **rotarlo primero**, limpiar el código después,
  y por último purgar el historial de git (`git filter-repo`).
