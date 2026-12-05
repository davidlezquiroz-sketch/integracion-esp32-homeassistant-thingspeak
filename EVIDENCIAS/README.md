# Evidencias de funcionamiento

Guardar aquí las capturas **con exactamente estos nombres** (PNG). Todas deben mostrar
una **etiqueta temporal** visible: tomar la pantalla completa (`Win + Impr Pant`) para que
aparezca el reloj de Windows con fecha y hora (activar *Mostrar segundos* en
*Configuración > Hora e idioma > Fecha y hora* o en la barra de tareas si se desea más
precisión). Tapar cualquier clave, contraseña o token.

| Archivo | Evidencia (lineamientos) | Qué debe mostrar | Etiqueta temporal |
|---|---|---|---|
| `01_esp32_operacion.png` | 1. Configuración del ESP32 | Dashboard de ESPHome con `sala-sistemas` en **ONLINE** y ventana de **LOGS** con lecturas `[dht]` de temperatura y humedad (opcional: foto del montaje) | Logs de ESPHome con hora `[HH:MM:SS]` + reloj de Windows |
| `02_home_assistant_entities.png` | 2. Integración con HA | *Ajustes > Dispositivos y servicios > ESPHome > Sala Sistemas* con las entidades `sensor.sala_sistemas_temperatura_z1` y `sensor.sala_sistemas_humedad_z1` y sus valores (o *Herramientas de desarrollador > Estados* filtrando `sala_sistemas`) | *Last changed* de la entidad + reloj de Windows |
| `03_home_assistant_automation.png` | 3. Automatización | Automatización **ThingSpeak - Enviar DHT11 Z1** (editor YAML o *Rastreo/Trace* de una ejecución) y/o `rest_command.yaml` | Fecha/hora de la última ejecución en el *Trace* + reloj |
| `04_http_post_execution.png` | 3. Ejecución HTTP POST | Resultado del envío: *Registro (Logbook)* con `ThingSpeak HTTP POST: HTTP 200 - entry_id N`, o la notificación del script **ThingSpeak - Enviar DHT11 Z1 (prueba manual)**, o *Herramientas de desarrollador > Acciones* ejecutando `rest_command.thingspeak_update` con la respuesta | Hora del registro / notificación + reloj |
| `05_integracion_completa.png` | Validación integral | Pantalla dividida: valores en Home Assistant **y** el mismo dato recibido en ThingSpeak (mismo minuto), idealmente con los logs del ESP32 visibles | Las tres marcas de tiempo coincidentes + reloj |

Este archivo y `.gitkeep` pueden conservarse junto a las imágenes.
