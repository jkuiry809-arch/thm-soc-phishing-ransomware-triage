# SOC Incident Report — Phishing & Ransomware Triage

**Sala vinculada:** [TryHackMe](https://tryhackme.com/rooms?tab=manage-rooms) · **Rol:** SOC Tier 1 Analyst · **Estado:** Simulación / Portafolio

## Resumen ejecutivo
Escenario de triaje enfocado en validar cabeceras de correo sospechosas, correlacionar ejecución anómala en endpoints y definir contención temprana antes de un cifrado masivo.

## Metodología de investigación
1. **Análisis de correo (evidence/sample-phishing.eml):** Discrepancia From vs Return-Path, saltos Received y URLs defangueadas.
2. **Telemetría y detección (detections/splunk-triage.spl):** Correlación de EventCode (1, 3, 4688) y patrones de ejecución/persistencia.
3. **Contención y erradicación (
notas/iocs-and-containment.md):** Aislamiento de host, revocación de sesiones y seguimiento de IOCs sanitizados.

## Criterios de calidad y ética
- Sin credenciales, tokens ni hashes reales de incidentes en producción.
- Enfoque en evidencia reproducible y reducción de falsos positivos.
