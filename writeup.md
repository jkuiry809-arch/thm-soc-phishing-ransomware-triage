# Write-up / Guía de referencia — SOC Lab: Phishing & Ransomware Triage

Guía metodológica vinculada a la sala de [TryHackMe](https://tryhackme.com/rooms?tab=manage-rooms).

## Flujo de triaje
1. **Correo y cabeceras:** Comparar From vs Return-Path, rutas Received y enlaces defangueados (evidence/sample-phishing.eml).
2. **Telemetría de host:** Correlacionar ejecución sospechosa y preparación de cifrado (detections/splunk-triage.spl).
3. **Contención y alcance:** Aislar el host afectado, revocar sesiones y documentar IOCs sanitizados en 
notas/iocs-and-containment.md.
