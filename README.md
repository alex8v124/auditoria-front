# auditoria-front · OECE SEACE (Frontend Vercel)

Interfaz web institucional (**Estado Peruano | MEF · OECE.**) del **Centro Integral de Auditoría TI (10 Ejes + CRUD Operativo + Remediación + Herramientas Grafana/SOAP/SIEM/OWASP ZAP/pgAudit)**.

## Despliegue en Vercel
1. Importar este repositorio en Vercel (**Framework Preset:** Other, **Output Directory:** .).
2. ercel.json redirige automáticamente /api/*, /soap/* y /metrics hacia https://auditoria-back-0vrv.onrender.com.
3. Si Render te asigna otra URL (por ejemplo https://auditoria-back-xxxx.onrender.com), edita únicamente las 3 líneas destination de ercel.json y haz redeploy.
