# Observabilidad con Grafana/Alloy/Loki – Windows Logon

Este repositorio agrupa configuraciones para observabilidad. Actualmente incluye un pipeline para eventos de inicio de sesión en Windows (éxito y fallo) usando Grafana Alloy → Loki y una regla de alerta en Grafana.

## Estructura

- `windows_logon/config.alloy`: Config de Grafana Alloy que lee el registro de Windows (Security), extrae campos de 4624/4625, etiqueta y envía a Loki.
- `windows_logon/alert.yaml`: Regla de alerta de Grafana que detecta inicios de sesión recientes desde Loki.

## Requisitos

- Grafana Alloy ejecutándose en Windows (permiso para leer el Event Log de "Security").
- Loki accesible (URL de `push`), con auth si aplica.
- Grafana 9/10 con un datasource de Loki configurado y un Contact Point (ej. Telegram) creado.

## Qué hace

- Ingesta:
  - `loki.source.windowsevent` filtra EventID 4624 (éxito) y 4625 (fallo) con LogonType 2, 3, 7, 10.
  - Extrae campos: `user`, `user_domain`, `source_ip`, `source_hostname`, `destination_host`, `auth_package`, `logon_process`, `logon_type`.
  - Normaliza `logon_type` a nombres (Interactive, Network, Unlock, RemoteInteractive).
  - Normaliza texto de estado en español: "Auditoría correcta" → `success`, "Auditoría errónea" → `failure`.
  - Añade etiqueta `job="windows-logon-events"` y envía a Loki.
- Alerta:
  - Consulta instantánea `count_over_time({job="windows-logon-events"}[1m])` para detectar cualquier evento en el último minuto.

## Despliegue

1) Configurar Alloy en Windows
- Edita `windows_logon/config.alloy` y establece `url` de Loki en el bloque `loki.write` (p. ej. `https://loki.ejemplo/loki/api/v1/push`). Añade auth si es necesario.
- Instala/ejecuta Alloy como servicio y apunta a este archivo de configuración.

2) Configurar la alerta en Grafana
- Asegura que el datasource de Loki en Grafana tiene un `UID` y reemplaza `datasourceUid` en `windows_logon/alert.yaml` con ese UID.
- Reemplaza `receiver` por el nombre de tu Contact Point.
- Opciones de carga:
  - Provisioning: coloca `alert.yaml` en la carpeta de provisioning de alertas y recarga.
  - UI: recrea la alerta con la misma consulta y condiciones.

Nota: Dependiendo de la versión de Grafana, puede que necesites ajustar la condición (p. ej. `A > 0` con un reduce/threshold) si tu instancia no interpreta `condition: A` directamente.

## Verificación rápida (LogQL)

- Eventos recientes: `{job="windows-logon-events"}`
- Solo fallos: `{job="windows-logon-events", status="failure"}`
- Por usuario: `{job="windows-logon-events", user="usuario"}`
- Conteo último minuto: `count_over_time({job="windows-logon-events"}[1m])`

Campos útiles como etiquetas: `user`, `user_domain`, `source_ip`, `source_hostname`, `destination_host`, `logon_type`, `status`.
